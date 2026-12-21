[🇹🇭 ภาษาไทย](README.md) | 🇬🇧 English

# School DMS: Multi-tenant Document Management Platform

> A public overview of a production document management system I built for schools.
> The source code is private (client project). This repo covers the **architecture**, **key design decisions** and **masked screenshots**.
> Real names, logos, student data and infrastructure details have been removed or blurred.

**Role:** Lead developer (architecture, backend, frontend, DevOps), working with an AI-assisted team (PM / architect / UX / QA roles)
**Timeline:** May – Nov 2026 · 232 commits

| | |
|---|---|
| **Frontend** | Angular 21 (standalone components, zoneless, signals), custom design system, i18n |
| **Backend** | Go · Fiber v2 · GORM · WebSocket hub |
| **Database** | MySQL / MariaDB (36 tables, shared-schema multi-tenancy) |
| **AI / OCR** | Google Gemini (field extraction) · Tesseract · Typhoon OCR · AksonOCR |
| **Storage** | Local disk + encrypted DB chunks + Wasabi (S3-compatible) |
| **Edge client** | Python scan agent (FastAPI, watchdog, PyMuPDF) on staff PCs |
| **DevOps** | Docker image shipped via Docker Hub, Firebase Hosting, GitHub Actions (build checks) |

**Scale (from source):** ~40k lines of Go · ~34k lines of TypeScript · ~298 API routes · **761 backend tests + 1,047 frontend tests**, all passing.

---

## 1. What the system does

1. **Document management for school staff.** Department folders with ACLs, version history, full-text and OCR search, PDF watermarking, share links, trash with 30-day retention, and a full audit log.
2. **Online requests for students and alumni.** Students and alumni request a replacement transcript (ปพ.1 / รบ.), pay the fee by PromptPay QR, upload a slip, track status, and chat with the finance team when there is an outstanding balance.
3. **Multi-tenant SaaS.** Many schools share one deployment. Data, branding, quotas and settings are isolated per school, and a platform admin manages the school lifecycle (create, suspend, restore, purge).

Four user groups, each with its own login and token type:

| Group | Login | Token |
|---|---|---|
| Staff | username + password | JWT 8h + rotating refresh token 30d |
| Current students | national ID + date of birth | separate JWT secret, 2h |
| Alumni | email + 6-digit OTP (after manual KYC) | separate JWT secret, 2h |
| Platform admin | separate credential set | staff JWT + `platform` org scope |

---

## 2. System architecture

```mermaid
flowchart LR
    subgraph Clients
        A1[Staff<br/>Angular SPA]
        A2[Student / Alumni<br/>Portal]
        A3[Platform Admin<br/>Console]
        SA[Local Scan Agent<br/>Python · watchdog]
    end

    subgraph Edge
        CDN[Firebase Hosting<br/>Angular build]
    end

    subgraph API["Go API · Fiber (single binary)"]
        MW[Middleware chain<br/>body limit → recover → log → security headers<br/>→ CORS → JWT → auth snapshot → org scope]
        H[Handlers<br/>documents · petitions · obligations<br/>OCR · storage · platform admin]
        WS[WebSocket hub<br/>one-time ticket auth]
        WK[Background workers<br/>trash purge · chat archive<br/>split cleanup · risk alerts]
    end

    subgraph Data
        DB[(MySQL / MariaDB<br/>org_id on every row)]
        FS[(Local disk<br/>./uploads, gzip)]
        S3[(Wasabi S3<br/>AES-256-GCM, org prefix)]
    end

    subgraph External
        GEM[Gemini<br/>field extraction]
        OCR[Tesseract / Typhoon / Akson]
        SMTP[SMTP mail]
    end

    A1 & A2 & A3 --> CDN
    A1 & A2 & A3 -- REST / JSON --> MW
    A2 -- WSS chat --> WS
    SA -- REST upload-scanned --> MW
    MW --> H
    H --> DB & FS & S3
    H --> GEM & OCR & SMTP
    WK --> DB & FS & S3
    WS --> DB
```

More diagrams (request lifecycle, upload pipeline, petition state machine, data model): **[docs/architecture.en.md](docs/architecture.en.md)**

### Layering rules I enforced

- **All authorization happens on the server.** The UI only hides buttons. Every rule (ACL, tenant, workflow gate) is checked in Go.
- **The tenant comes from the signed token, never from the request body.** Every data-access function takes `orgID` as its first parameter.
- **Additive-only schema changes.** New columns are nullable or have defaults, so old and new code can run against the same database.
- **Architecture tests.** Some tests scan the source tree and fail the build when a rule is broken, for example "every table with `org_id` must be in the tenant purge order" or "platform-admin routes must sit behind the admin guard".

### Middleware: the gates every request passes

Every request passes a fixed chain: body limit → recover → log → security headers → CORS → JWT (a separate secret per user group) → auth snapshot (live permissions from the DB) → org scope. Checks that need no database run before checks that do, so junk requests are dropped before they cost anything. Rate limits and account lockout sit only on risky routes such as login and OTP.

Layer-by-layer details, why the order matters, lessons from production and example code: **[docs/architecture.en.md → Middleware, layer by layer](docs/architecture.en.md#11-middleware-layer-by-layer)**

---

## 3. Screenshots (masked)

| Portal selection & staff sign-in | Staff dashboard |
|---|---|
| ![Portal selection](docs/screenshots/01-portal-select.png) | ![Dashboard](docs/screenshots/02-dashboard.png) |
| **Petition inbox (finance)** | **Outstanding-balance check, payment confirmation & installment approval** |
| ![Petition inbox](docs/screenshots/03-petition-inbox.png) | ![Petition review](docs/screenshots/04-petition-review-approval.png) |
| **AI OCR: split one scanned PDF into per-student records** | **Version history & uploading a new version** |
| ![AI split](docs/screenshots/05-ai-ocr-split-confirm.png) | ![Version history](docs/screenshots/06-version-history.png) |
| **Alumni self-service portal (dashboard)** | |
| ![Alumni portal](docs/screenshots/07-alumni-portal.png) | |

> Screenshots from the latest release (e-transcript). Student names and IDs, transcript content and payment-slip images are blurred. All data shown is test data.

---

## 4. Problems & solutions

### 4.1 One database, many schools: preventing cross-tenant data leaks

**Problem.** A separate database per school was too expensive to run and maintain. With one shared schema, a single query that forgets `WHERE org_id = ?` leaks one school's student records to another school.

**Solution.**
- Shared schema with an `org_id` column on every tenant table (only 4 platform-level tables are exempt).
- `org_id` is resolved **only** from the server-signed JWT (staff) or from the matched row at login (students and alumni). The request body is never trusted.
- Every store function has the signature `func X(orgID string, ...)`. The few lookups that run before the org is known (login, refresh, share link) are named and reviewed separately.
- Wasabi object keys are always `<org_id>/...` and are built by one central function that validates the org id and sanitizes paths (no path traversal).
- Tenant deletion is soft-delete → preview → typed confirmation → purge in a **child-before-parent order**. A test fails if a new table with `org_id` is not in that order.

### 4.2 Duplicate uploads from three entry points, with a race condition

**Problem.** Documents arrive from the web uploader, the scan agent on staff PCs, and the PDF split tool. Duplicates wasted storage and AI credits. A plain "check, then insert" approach also failed when two uploads of the same file landed at the same moment.

**Solution.**
```mermaid
sequenceDiagram
    participant UI as Angular / Scan Agent
    participant API as Go API
    participant L as Per-org hash lock (in-memory)
    participant DB as MySQL
    UI->>API: pre-flight duplicate check (SHA-256 x 1..100, rate-limited)
    API-->>UI: early warning (before upload)
    UI->>API: upload document (multipart)
    API->>API: recompute SHA-256 on original bytes (never trust client hash)
    API->>L: lock(org, hash)
    API->>DB: SELECT ... WHERE org_id=? AND content_hash=? AND folder readable
    alt duplicate
        API-->>UI: 409 DUPLICATE_DOCUMENT (+ up to 5 matches)
    else new
        API->>API: write file, OCR, quota, AI credit
        API->>DB: INSERT document
        API-->>UI: 201
    end
    API->>L: unlock
```
- Two hashes with different jobs: `content_hash` (original bytes, used for dedup) and `file_hash` (bytes stored after gzip, used for integrity).
- The duplicate check runs **before** OCR, quota accounting and AI billing, so a rejected file costs nothing.
- Files in trash still count as duplicates, and the user is asked to restore the original instead. The source of a split is excluded, because new documents are supposed to come from it.

### 4.3 OCR at scale without burning the AI budget

**Problem.** Schools scan stacks of transcripts as one PDF (40+ students per file). Sending every page to an LLM is slow and expensive, and LLM output can be wrong.

**Solution: a cheapest-first pipeline.**
1. Read the PDF text layer. If it contains more than 50 Thai characters, the PDF is digital and no AI is used.
2. Otherwise render the page at 350 DPI and ask Gemini for structured fields (student ID, name, year, document number).
3. If fields are missing, fall back to the OCR engine the school chose (Tesseract, Typhoon or Akson), then validate with rules (for example the 13-digit national ID checksum).
4. Pages are processed 3 at a time in parallel.

**Billing model: reserve → commit → discard.** A split job reserves credits. Credits are committed only after the split pieces are stored, and discarded if the user cancels or the job is stale for more than 24h. When credits run out, the system **degrades to plain OCR** and keeps working, with warnings at 20/15/10/5% remaining.

### 4.4 A two-gate approval workflow under concurrency

**Problem.** A replacement transcript must not be issued while the requester has unpaid dues, or before finance confirms the fee transfer. Several staff members work the same queue, so two clicks can collide.

**Solution: an explicit state machine with compare-and-set transitions.**
```mermaid
stateDiagram-v2
    [*] --> pending_review: request submitted
    pending_review --> cleared: finance finds no dues
    pending_review --> obligation_found: dues found (note required)
    obligation_found --> payment_reported: requester uploads slip
    obligation_found --> deferral_requested: asks to defer (≤180 days)
    deferral_requested --> deferred: approved
    deferral_requested --> obligation_found: rejected (reason required)
    deferred --> payment_reported
    payment_reported --> resolved: finance confirms transfer
    payment_reported --> obligation_found: transfer not found
    cleared --> [*]
    resolved --> [*]
```
- Each transition is `UPDATE ... SET status = B WHERE id = ? AND status = A`. If no row is affected, the API returns **409** and the UI reloads.
- **Gate 1 (registrar):** a petition can move to `in_progress` or `approved` only when its obligation check is cleared or resolved.
- **Gate 2 (finance):** if the fee is above 0 and a slip is attached, finance must confirm the transfer first.
- `approved` and `rejected` are terminal and cannot be edited.
- Finance chats with the requester through a WebSocket. A browser cannot send an `Authorization` header on a WebSocket, so the client first gets a **45-second, single-use ticket**. Caps apply per user, per room and globally (1,500), idle connections are closed after 75s, and finance-internal notes are never sent to the requester.

### 4.5 Stateless JWT, but disabling an account must take effect at once

**Problem.** A JWT stays valid until it expires. A suspended staff member, or one whose role changed, would keep old permissions for up to 8 hours.

**Solution.**
- **Auth snapshot:** every request re-reads role, department and status from the database through a 20-second per-user cache, so permissions are never taken from the token.
- A `token_valid_after` timestamp on the user row revokes all older tokens after a password change or forced logout (`401 SESSION_REVOKED`).
- **Three separate signing keys** for staff, students and alumni. A student token (weaker credential: ID + birthday) cannot be replayed against staff routes.
- If the status lookup fails because of an infrastructure error, the API returns **503, not 401**, so the SPA does not log every user out during a DB blip.

### 4.6 A schema change that locked everyone out, and the safety net that followed

**Problem.** A new column on `users` was deployed to a database created before that column existed. The auth query failed on every request, the error was read as "account disabled", and nobody could log in.

**Solution (3 layers).**
1. At boot, critical columns are back-filled if missing.
2. A generic **additive safety net** creates missing tables and columns. It never alters types or drops anything, and it is safe to run repeatedly. It deliberately skips `org_id`, which needs a backfill first.
3. The auth layer distinguishes "cannot read status" (503) from "disabled" (401).

### 4.7 Files must survive disk loss on ephemeral hosts

**Problem.** Some hosting targets have ephemeral disks, and a redeploy could silently lose uploaded documents.

**Solution: three storage tiers.** (1) Local disk, gzip-compressed when that saves at least 5%. (2) AES-256-GCM encrypted 1 MiB chunks in the database. (3) Encrypted objects on Wasabi under an org prefix. If a file is missing on disk at read time, the API **restores it from an encrypted copy and writes it back** without the user noticing. Encryption is fail-closed: if a file cannot be encrypted, it is not shipped off-server.

---

## 5. Known trade-offs (on purpose)

| Decision | Benefit | Cost / next step |
|---|---|---|
| Rate limiters, login lockouts, the dedup lock and the chat hub are in memory | Simple, no Redis to operate | The API must run as **one instance**. Scaling out means moving this state to Redis or the DB |
| Shared schema + `org_id` | Cheap, one migration path | Needs discipline, so tests enforce the rules |
| Workers run as goroutines in the API process | No external scheduler | Jobs are idempotent and re-run at boot to make up for restarts |
| AI is charged only after successful storage | Users never pay for failed jobs | A small gap remains when users cancel mid-way, and the owner accepted it |

---

## 6. Testing & quality

- **Backend:** unit + integration tests against a real MySQL test database. 761 top-level tests (789 including subtests), 0 failing.
- **Frontend:** Vitest, 1,047 tests in 105 files.
- **Architecture tests** that scan the Go source for tenant and security rule violations.
- **CI:** GitHub Actions checks that the Go and Angular builds pass on every push.

---

## Repository layout (this showcase)

```
.
├── README.md                 ← Thai version
├── README.en.md              ← you are here
└── docs/
    ├── architecture.md       ← Thai version
    ├── architecture.en.md    ← request lifecycle, upload pipeline, data model, deployment
    └── screenshots/          ← masked UI captures
```

*The source code is not published. Ask me if you would like a walkthrough.*
