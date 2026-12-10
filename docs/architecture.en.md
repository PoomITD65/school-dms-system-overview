[🇹🇭 ภาษาไทย](architecture.md) | 🇬🇧 English

# Architecture deep dive

[← back to README](../README.en.md)

## 1. Request lifecycle

Each request passes through a fixed middleware chain before it reaches business logic. Every stage does one job (defense in depth), and the order matters.

```mermaid
flowchart TD
    R[HTTP request] --> P0[BodyLimit 25 MB<br/>server level]
    P0 --> P1[Recover panic]
    P1 --> P2[Request logger]
    P2 --> P3[Security headers<br/>OWASP baseline]
    P3 --> P4[CORS allow-list]
    P4 --> G{Route group}
    G -->|public| PUB[Landing, branding, login<br/>+ per-route rate limit / AuthGate]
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

## 1.1 Middleware, layer by layer

| # | Layer | What it does | What goes wrong without it |
|---|---|---|---|
| 0 | **BodyLimit 25 MB** (server level) | Rejects oversized requests while the body is read | Large requests can exhaust memory and take the server down |
| 1 | **Recover** | Catches a panic and answers 500 for that one request | One bug kills the whole process and logs out every user |
| 2 | **Logger** | Logs method, path, status and latency (never tokens or passwords) | No way to investigate incidents afterwards |
| 3 | **Security headers** | Sends OWASP baseline headers, such as no MIME sniffing, no framing, no caching of sensitive responses | The browser does not help against clickjacking or content-type confusion |
| 4 | **CORS allow-list** | Allows only the configured web origins, never `*` | Other sites can call the API from the user's browser |
| 5 | **JWT verification** (per route group) | Verifies the signature with that group's secret (staff / student / alumni) and checks expiry | A token from a group with weaker credentials could be used on staff routes |
| 6 | **Auth snapshot** | Loads role, department, account status and school status from the DB (20 s cache) | A suspended or downgraded account keeps working until its token expires (8 h) |
| 7 | **Org scope** | Puts the `org_id` from the token into the request context. Handlers read it only from there | A user sends another school's `org_id` and reads its data |
| 8 | **Group guards** | Platform admin routes require role `platform_admin` and org `platform` | School staff reach the console that manages every school |

**Per-route guards (not applied to every route)**

- **Rate limits** sit only where guessing or spam is a risk: login, OTP requests, KYC submission, alumni name search, the duplicate pre-check, and chat messages.
- **Account and IP lockout.** 5 failed logins in 5 minutes lock the account for 5 minutes (each school can tune this). 20 failures lock the IP. Usernames are normalized before counting, because the database compares names case-insensitively.
- **AuthGate** runs password, OTP and PIN checks for the same account one at a time, so parallel requests cannot slip past the failure counter.

### Why the order matters

- **Cheap checks run before expensive ones.** Body limit and CORS need no database, so they run before JWT verification and the auth snapshot, which do. Junk requests are dropped before they cost anything.
- **Recover is the outermost middleware** (after the server-level body limit), so it catches panics from every layer inside it.
- **The auth snapshot runs before org scope.** If a school is suspended, the request is rejected before its `org_id` is used.
- **Route groups are registered in order.** Public routes come before the staff group, which has an empty prefix (see the pitfalls above).

### Lessons from production

- **401 and 503 mean different things.** When the database hiccupped, the auth snapshot used to answer 401. The SPA read that as an expired token and sent every user back to the login page. It now answers 503, and the SPA keeps the session and retries.
- **Read the IP from the right side of `X-Forwarded-For`.** The client controls the left-most value. Trusting it would let an attacker rotate fake IPs to dodge the IP lockout. If the trusted hop count is wrong, a whole school shares one IP counter and gets locked out together.
- **Fiber prefix pitfall.** A new route that started like the `/student` group was caught by the student guard and returned 401. This really happened, so a test now assembles all routes and probes them.
- **WebSocket cannot send headers.** Chat does not go through the normal JWT layer. The client first gets a 45-second single-use ticket from a REST endpoint that does pass every layer.

### Example code: middleware order

> Written from scratch to illustrate the pattern. It is not copied from the real system's source.

```go
app := fiber.New(fiber.Config{BodyLimit: 25 << 20}) // 0. drop big requests at server level

app.Use(recover.New())          // 1. a panic does not kill the process
app.Use(logger.New())           // 2. never logs the Authorization header
app.Use(securityHeaders())      // 3. nosniff, frame deny, no-store
app.Use(cors.New(cors.Config{   // 4. allow-list only
    AllowOrigins: cfg.AllowedOrigins,
}))

api := app.Group("/api/v1")

// Public: must be registered before the empty-prefix staff group
api.Post("/auth/login", loginLimiter, authGate, h.StaffLogin)

// Students / alumni: separate signing secrets
student := api.Group("/student", jwtFor(cfg.StudentSecret))
student.Get("/petitions", h.MyPetitions)

// Staff: JWT → snapshot → org scope
staff := api.Group("", jwtFor(cfg.StaffSecret), authSnapshot(20*time.Second), orgScope())
staff.Get("/documents", h.ListDocuments)

// Platform admin: nested in the staff group, then role + special org check
platform := staff.Group("/platform", requirePlatformAdmin())
platform.Post("/orgs/:id/suspend", h.SuspendOrg)

func authSnapshot(ttl time.Duration) fiber.Handler {
    return func(c *fiber.Ctx) error {
        snap, err := snapshots.Get(c.UserContext(), userID(c), ttl)
        switch {
        case err != nil:
            return fiber.NewError(503, "AUTH_STATUS_UNAVAILABLE") // not 401
        case snap.Disabled || snap.OrgSuspended:
            return fiber.NewError(401, "ACCOUNT_DISABLED")
        case issuedAt(c).Before(snap.TokenValidAfter):
            return fiber.NewError(401, "SESSION_REVOKED")
        }
        c.Locals("auth", snap) // handlers use role/department from here, not from claims
        return c.Next()
    }
}
```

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

## 6. Deployment

```mermaid
flowchart LR
    subgraph Dev["Developer machine (me)"]
        SRC[Source code]
        FEB[npm run build:firebase<br/>Angular production build]
        BEB[docker build<br/>Go API image]
    end

    subgraph Hosting["Firebase"]
        FH[Firebase Hosting<br/>Angular web app]
    end

    REG[(Docker Hub<br/>image registry)]

    subgraph Server["Server run by the team lead"]
        PULL[docker pull + run]
        API[Go API container<br/>dbsetup → server]
        DB[(MySQL / MariaDB)]
    end

    W[(Wasabi S3)]
    U[Users / browser]

    SRC --> FEB -->|firebase deploy| FH
    SRC --> BEB -->|docker push| REG
    REG -->|team lead pulls and runs it| PULL --> API
    API --> DB
    API --> W
    U --> FH
    U -->|REST / WebSocket| API
```

**How it was actually shipped**

1. **Frontend:** built on my machine with the Firebase config, then deployed straight to Firebase Hosting with `firebase deploy`.
2. **Backend:** built as a Docker image and pushed to Docker Hub (with an access token, not the account password).
3. **The team lead** pulled the image and ran it on the server they manage. Production configuration and secrets live on the server side.

**What makes this hand-off safe**

- **One image runs anywhere.** Secrets (JWT keys, encryption key, database credentials) are injected at runtime through the environment and never baked into the image, so the image can be handed to someone else without exposing them.
- **`dbsetup` runs before the server at every container start.** It is idempotent and only adds to the schema, so whoever runs the image never has to run migrations by hand.
- **In production the server refuses to boot** with default or duplicate JWT secrets, so a bad configuration shows up at start-up, not after go-live.
- **The frontend and backend live on different domains,** so the backend's CORS allow-list must match the Firebase domain, and both must use HTTPS.
- GitHub Actions checks that the backend and frontend build on every push, but it is not used to deploy.
