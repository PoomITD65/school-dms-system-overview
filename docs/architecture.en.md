[🇹🇭 ภาษาไทย](architecture.md) | 🇬🇧 English

# Architecture deep dive

[← back to README](../README.en.md)

## 1. Request lifecycle

Each request passes through a fixed middleware chain before it reaches business logic. Every stage does one job (defense in depth), and the order matters.

```mermaid
flowchart TD
    R[HTTP request] --> P1[Recover panic]
    P1 --> P2[Request logger]
    P2 --> P3[Security headers<br/>OWASP baseline]
    P3 --> P4[CORS allow-list]
    P4 --> P5[Body limit 25 MB]
    P5 --> G{Route group}
    G -->|public| PUB[Landing, branding,<br/>login endpoints]
    G -->|/student, /alumni| SJ[Student / Alumni JWT<br/>separate secrets]
    G -->|staff| J[Staff JWT verify]
    J --> SNAP[Auth snapshot<br/>role, dept, status from DB<br/>20 s cache]
    SNAP -->|disabled| E401[401 ACCOUNT_DISABLED]
    SNAP -->|token issued before revoke time| E401b[401 SESSION_REVOKED]
    SNAP -->|DB error| E503[503, so the client keeps the session]
    SNAP -->|ok| ORG[Resolve org_id from token]
    ORG --> ACL[Folder ACL / role / dept checks]
    ACL --> H[Handler → store funcs orgID first]
    G -->|platform admin| PA[Staff JWT + role=platform_admin<br/>+ org=platform]
```

**Routing pitfalls we documented and guarded with tests**

- Fiber matches route groups by prefix, so a new public route that starts like `/student...` gets caught by the student auth group and returns 401.
- The staff group uses an empty prefix, so it covers every route registered after it. Public routes must be registered first.
- Uploaded files are never served statically. Every file read goes through an API that checks permissions, because storage paths can be guessed.
- The client IP is read from `X-Forwarded-For` **from the right**, using a configured number of trusted proxy hops, because the left-most value can be spoofed.

## 2. Upload pipeline

```mermaid
flowchart LR
    U[File] --> A[Permission check<br/>folder ACL]
    A --> B[Size + extension +<br/>magic-byte sniffing]
    B --> C[SHA-256 dedup<br/>per-org lock]
    C --> D[Quota check<br/>disk + Wasabi]
    D --> E[Write to disk<br/>gzip if ≥5% saving]
    E --> F[Extract first 2,000 chars<br/>for search]
    F --> G[(DB insert)]
    G -->|fail| X[Delete file,<br/>no AI charge]
    G -->|ok| H[Commit AI usage]
    H --> I[Async backup<br/>DB chunks + Wasabi]
```

- File types are checked by their **real leading bytes**, not by extension. DOCX and XLSX share the ZIP signature, and DOC and XLS share OLE, which the validator takes into account.
- New versions use **optimistic concurrency**. The client sends the base version, and the API returns `409 VERSION_CONFLICT` if someone else saved first.
- PDF previews and share links are watermarked with the viewer's identity.

## 3. PDF split with AI naming

Schools scan a whole class of transcripts as one PDF. The split flow turns it into one document per student:

```mermaid
sequenceDiagram
    participant UI as Angular
    participant API as Go API
    participant AI as Gemini / OCR
    participant DB as MySQL
    UI->>API: upload merged PDF
    API->>DB: mark "pending split" (hidden from lists)
    UI->>API: request suggestions
    API->>AI: per-page field extraction (3 in parallel)
    AI-->>API: student id, name, year, doc no.
    API-->>UI: proposed page ranges + names
    Note over UI: User reviews and edits ranges and names
    UI->>API: confirm split (ranges ≤ 500, non-overlapping)
    API->>API: compare-and-set: still "pending split"?
    API->>API: cut pieces, dedup + quota per piece
    API->>DB: insert all pieces in ONE transaction
    API->>DB: commit reserved AI credits for stored pages only
    API-->>UI: 201 (or 409 and nothing changed)
```

- Student identity fields (national ID, birth date) can only be edited by the registrar department or an admin. The birth date becomes the student's login credential, so this follows separation of duties.
- A cleanup worker releases splits that have been pending for more than 24h, and releases their reserved credits.

## 4. Data model (simplified)

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ DEPARTMENTS : has
    ORGANIZATIONS ||--o{ USERS : has
    DEPARTMENTS ||--o{ USERS : employs
    DEPARTMENTS ||--o{ FOLDERS : owns
    FOLDERS ||--o{ FOLDERS : parent_of
    FOLDERS ||--o{ FOLDER_PERMISSIONS : grants
    FOLDERS ||--o{ DOCUMENTS : contains
    DOCUMENTS ||--o{ DOCUMENT_VERSIONS : history
    DOCUMENTS ||--o{ FILE_BACKUP_CHUNKS : "encrypted copy"
    DOCUMENTS ||--o{ SHARE_TOKENS : shared_by
    ORGANIZATIONS ||--o{ STUDENT_RECORDS : has
    STUDENT_RECORDS ||--o{ PETITIONS : files
    PETITIONS ||--|| OBLIGATION_CHECKS : gated_by
    OBLIGATION_CHECKS ||--o{ OBLIGATION_CHECK_HISTORY : audit
    OBLIGATION_CHECKS ||--o| OBLIGATION_CHAT_THREADS : chat
    OBLIGATION_CHAT_THREADS ||--o{ OBLIGATION_CHAT_MESSAGES : messages
    ORGANIZATIONS ||--o{ AI_CREDIT_LEDGER : wallet
    ORGANIZATIONS ||--o{ AUDIT_LOGS : logs

    DOCUMENTS {
        string id "doc-<16 random chars>"
        string org_id
        string folder_id
        string content_hash "SHA-256 of original bytes (dedup)"
        string file_hash "hash of stored bytes (integrity)"
        bool   in_trash
        text   ocr_text
    }
    OBLIGATION_CHECKS {
        string id
        string org_id
        enum   status "pending_review…resolved"
        datetime closed_at "starts chat retention"
    }
```

**Conventions**

- **Random string primary keys** (`doc-xxxxxxxxxxxxxxxx`). Short sequential IDs once collided when several tenants wrote at the same time.
- **`org_id` on every tenant table**, plus composite indexes that start with `org_id`.
- **Relations are enforced in code** (few declared foreign keys), so deletes follow an explicit child-before-parent order that a test keeps complete.
- **Secrets and personal files are encrypted at rest** with AES-256-GCM (values prefixed `enc:v1:`). Passwords, PINs and OTPs are hashed with bcrypt.
- **Chat retention.** A chat is kept until its case is really closed (cleared, resolved or cancelled), then kept 30–365 more days (90 by default). After that it is archived as encrypted JSON and the rows are deleted, which supports PDPA erasure requests.

## 5. Background workers

| Worker | Interval | Behaviour |
|---|---|---|
| Trash purge | 24 h | Permanently deletes documents that have been in trash for more than 30 days (disk, DB copy, all versions, Wasabi) |
| Chat retention | 1 h | Archives closed cases past retention, **encrypted copy first**, then deletes rows |
| Stale split cleanup | periodic | Releases "pending split" status and reserved credits after 24 h |
| Cyber-risk alerts | 15 min | Scores security signals and emails admins |
| API usage rollup | 1 min | Flushes in-memory counters to `api_usage_hourly` |
| Hash backfill / file backup | at boot | Fills missing hashes and backs up files that are not yet copied |

All workers are **idempotent**, also run at boot to make up for restarts, skip suspended tenants, and write audit entries as the `system` user.

## 6. Deployment topology

```mermaid
flowchart LR
    Dev[git push] --> GH[GitHub Actions]
    GH -->|go build + vet| IMG[Docker image → GHCR<br/>tags: branch, sha-xxxxxxx]
    GH -->|ng build| FE[Static bundle]
    FE --> HOST[Firebase Hosting / CDN]
    IMG --> VM[Docker host<br/>dbsetup → server]
    VM --> DB[(Managed MySQL)]
    VM --> W[(Wasabi)]
    subgraph On-prem option
        NG[nginx container<br/>/api → backend:8001<br/>WS upgrade, 25 MB body]
    end
```

- `dbsetup` runs before the server at every container start. It is idempotent and creates or extends the schema additively.
- Secrets are injected at runtime and never baked into the image. In production the server **refuses to boot** with default or duplicate JWT secrets.
- Images are pinned by `sha-` tag for rollback.
