🇹🇭 ภาษาไทย | [🇬🇧 English](architecture.en.md)

# เจาะลึกสถาปัตยกรรม

[← กลับไปหน้า README](../README.md)

## 1. วงจรชีวิตของคำขอ (Request lifecycle)

ทุกคำขอต้องผ่านชุด middleware ที่เรียงลำดับตายตัวก่อนถึงตรรกะธุรกิจ แต่ละด่านทำหน้าที่เดียว (defense in depth) และลำดับของด่านมีผลต่อผลลัพธ์

```mermaid
flowchart TD
    R[HTTP request] --> P0[BodyLimit 25 MB<br/>ระดับ server]
    P0 --> P1[กัน panic]
    P1 --> P2[บันทึก log คำขอ]
    P2 --> P3[Security headers<br/>ตามแนว OWASP]
    P3 --> P4[CORS allow-list]
    P4 --> G{กลุ่ม route}
    G -->|สาธารณะ| PUB[Landing, branding, ล็อกอิน<br/>+ rate limit / AuthGate รายจุด]
    G -->|/student, /alumni| SJ[JWT นักเรียน / ศิษย์เก่า<br/>secret แยกกัน]
    G -->|เจ้าหน้าที่| J[ตรวจ JWT เจ้าหน้าที่]
    J --> SNAP[Auth snapshot<br/>อ่าน role, แผนก, สถานะจาก DB<br/>แคช 20 วินาที]
    SNAP -->|บัญชีถูกปิด| E401[401 ACCOUNT_DISABLED]
    SNAP -->|token ออกก่อนเวลาเพิกถอน| E401b[401 SESSION_REVOKED]
    SNAP -->|DB ขัดข้อง| E503[503 ให้ client คงเซสชันไว้]
    SNAP -->|ผ่าน| ORG[หา org_id จาก token]
    ORG --> ACL[ตรวจ ACL โฟลเดอร์ / role / แผนก]
    ACL --> H[Handler → ฟังก์ชันข้อมูลรับ orgID ก่อน]
    G -->|ผู้ดูแลแพลตฟอร์ม| PA[JWT เจ้าหน้าที่ + role=platform_admin<br/>+ org=platform]
```

**กับดักเรื่อง routing ที่บันทึกไว้และมีเทสต์คุม**

- Fiber จับกลุ่ม route ด้วย prefix ถ้าตั้ง route สาธารณะใหม่ให้ขึ้นต้นเหมือน `/student...` จะถูกด่านยืนยันตัวตนของนักเรียนดักไว้และตอบ 401
- กลุ่มเจ้าหน้าที่ใช้ prefix ว่าง จึงครอบทุก route ที่ลงทะเบียนหลังมัน route สาธารณะต้องลงทะเบียนก่อน
- ไฟล์ที่อัปโหลดไม่ถูกเสิร์ฟแบบ static ทุกการอ่านไฟล์ต้องผ่าน API ที่ตรวจสิทธิ์ เพราะ path ของไฟล์เดาได้
- อ่าน IP ผู้ใช้จาก `X-Forwarded-For` **จากทางขวา** ตามจำนวน proxy ที่ตั้งไว้ว่าเชื่อถือได้ เพราะค่าซ้ายสุดปลอมได้

## 1.1 Middleware ทีละชั้น

| ลำดับ | ชั้น | ทำอะไร | ถ้าไม่มีจะเกิดอะไร |
|---|---|---|---|
| 0 | **BodyLimit 25 MB** (ตั้งที่ระดับ server) | ปฏิเสธคำขอที่ใหญ่เกินตั้งแต่ตอนอ่าน body | คำขอขนาดใหญ่กินหน่วยความจำจนเซิร์ฟเวอร์ล่มได้ |
| 1 | **Recover** | จับ panic แล้วตอบ 500 ให้คำขอนั้นคำขอเดียว | บั๊กจุดเดียวทำให้ process ทั้งตัวดับ ผู้ใช้ทุกคนหลุด |
| 2 | **Logger** | บันทึกเมธอด path สถานะ และเวลาที่ใช้ (ไม่บันทึก token หรือรหัสผ่าน) | สืบปัญหาย้อนหลังไม่ได้ |
| 3 | **Security headers** | ส่ง header ป้องกันพื้นฐานตามแนว OWASP เช่น ห้าม sniff ชนิดไฟล์ ห้ามฝังเฟรม ห้ามแคชข้อมูลลับ | เบราว์เซอร์ไม่ช่วยกัน clickjacking หรือการเดาชนิดไฟล์ |
| 4 | **CORS allow-list** | อนุญาตเฉพาะ origin ของหน้าเว็บที่ตั้งไว้ ไม่ใช้ `*` | เว็บอื่นเรียก API แทนผู้ใช้จากเบราว์เซอร์ได้ |
| 5 | **ตรวจ JWT** (แยกตามกลุ่ม route) | ตรวจลายเซ็นด้วย secret ของกลุ่มนั้น (เจ้าหน้าที่ / นักเรียน / ศิษย์เก่า) และตรวจวันหมดอายุ | token ของกลุ่มที่เครดิตอ่อนกว่าเอาไปใช้กับ route เจ้าหน้าที่ได้ |
| 6 | **Auth snapshot** | อ่านบทบาท แผนก สถานะบัญชี และสถานะโรงเรียนจาก DB (แคช 20 วินาที) | ระงับบัญชีหรือลดสิทธิ์แล้วยังใช้ได้จนกว่า token หมดอายุ (8 ชม.) |
| 7 | **กำหนดขอบเขตโรงเรียน (org scope)** | ใส่ `org_id` จาก token ลงใน context ของคำขอ handler อ่านจากที่นี่เท่านั้น | ผู้ใช้ส่ง `org_id` ของโรงเรียนอื่นมาแล้วเห็นข้อมูลข้ามโรงเรียน |
| 8 | **ด่านเฉพาะกลุ่ม** | ผู้ดูแลแพลตฟอร์มต้องมี role `platform_admin` และ org `platform` | เจ้าหน้าที่โรงเรียนเข้าหน้าจัดการทุกโรงเรียนได้ |

**ด่านเฉพาะจุด (ไม่ได้ครอบทุก route)**

- **Rate limit** ติดเฉพาะจุดที่เสี่ยงต่อการเดาหรือสแปม ได้แก่ ล็อกอิน ขอ OTP ยื่น KYC ค้นชื่อศิษย์เก่า ตรวจไฟล์ซ้ำล่วงหน้า และส่งข้อความแชต
- **ล็อกบัญชีและ IP** ล็อกอินผิด 5 ครั้งใน 5 นาทีล็อกบัญชี 5 นาที (แต่ละโรงเรียนปรับได้) ผิด 20 ครั้งล็อก IP ชื่อผู้ใช้ถูก normalize ก่อนนับ เพราะฐานข้อมูลเทียบชื่อแบบไม่สนตัวพิมพ์
- **AuthGate** ให้คำขอที่ตรวจรหัสผ่าน OTP หรือ PIN ของบัญชีเดียวกันทำทีละคำขอ กันการยิงขนานหลายคำขอพร้อมกันเพื่อหลบตัวนับครั้งที่ผิด

### ทำไมลำดับถึงสำคัญ

- **ด่านถูกวางไว้ก่อนด่านแพง** การจำกัดขนาด body และ CORS ไม่ต้องใช้ฐานข้อมูล จึงอยู่ก่อนการตรวจ JWT และ auth snapshot ที่ต้องอ่าน DB คำขอขยะจึงถูกตัดก่อนจะกินทรัพยากร
- **Recover ต้องอยู่นอกสุด** (หลัง BodyLimit ที่ทำในระดับ server) เพื่อให้จับ panic จากทุกชั้นที่อยู่ข้างในได้
- **Auth snapshot ต้องมาก่อน org scope** เพราะถ้าโรงเรียนถูกระงับ ต้องปฏิเสธก่อนจะเอา `org_id` ไปใช้
- **กลุ่ม route ลงทะเบียนตามลำดับ** route สาธารณะต้องลงทะเบียนก่อนกลุ่มเจ้าหน้าที่ที่ใช้ prefix ว่าง (ดูกับดักด้านบน)

### บทเรียนจากระบบจริง

- **401 กับ 503 คนละความหมาย** เดิมตอนฐานข้อมูลขัดข้อง auth snapshot ตอบ 401 หน้าเว็บจึงคิดว่า token หมดอายุและพาผู้ใช้ไปหน้าล็อกอินทั้งระบบ ตอนนี้ตอบ 503 และหน้าเว็บคงเซสชันไว้แล้วลองใหม่
- **อ่าน IP จากทางขวาของ `X-Forwarded-For`** ค่าซ้ายสุดผู้ใช้ใส่เองได้ ถ้าเชื่อค่านั้น ผู้โจมตีจะเปลี่ยน IP ปลอมไปเรื่อยๆ เพื่อหลบการล็อก IP ได้ และถ้าตั้งจำนวน proxy ไม่ตรง ทั้งโรงเรียนจะใช้ตัวนับ IP ร่วมกันแล้วโดนล็อกพร้อมกัน
- **กับดัก prefix ของ Fiber** route ใหม่ที่ขึ้นต้นเหมือนกลุ่ม `/student` ถูกด่านของนักเรียนดักและตอบ 401 เคยเกิดจริง จึงเขียนเทสต์ที่ประกอบ route ทั้งหมดแล้วยิงตรวจ
- **WebSocket ส่ง header ไม่ได้** แชตจึงไม่ผ่านด่าน JWT ปกติ แต่ใช้ตั๋วอายุ 45 วินาทีที่ใช้ได้ครั้งเดียว ขอผ่าน REST ที่ผ่านด่านครบแล้ว

### โค้ดตัวอย่าง: ลำดับ middleware

> โค้ดนี้เขียนขึ้นใหม่เพื่ออธิบายรูปแบบเท่านั้น ไม่ได้คัดลอกจากซอร์สของระบบจริง

```go
app := fiber.New(fiber.Config{BodyLimit: 25 << 20}) // 0. ตัดคำขอใหญ่ตั้งแต่ระดับ server

app.Use(recover.New())          // 1. panic ไม่ทำให้ process ดับ
app.Use(logger.New())           // 2. ไม่ log header Authorization
app.Use(securityHeaders())      // 3. nosniff, frame deny, no-store
app.Use(cors.New(cors.Config{   // 4. allow-list เท่านั้น
    AllowOrigins: cfg.AllowedOrigins,
}))

api := app.Group("/api/v1")

// สาธารณะ: ต้องลงทะเบียนก่อนกลุ่มเจ้าหน้าที่ที่ใช้ prefix ว่าง
api.Post("/auth/login", loginLimiter, authGate, h.StaffLogin)

// นักเรียน / ศิษย์เก่า: secret คนละชุด
student := api.Group("/student", jwtFor(cfg.StudentSecret))
student.Get("/petitions", h.MyPetitions)

// เจ้าหน้าที่: JWT → snapshot → org scope
staff := api.Group("", jwtFor(cfg.StaffSecret), authSnapshot(20*time.Second), orgScope())
staff.Get("/documents", h.ListDocuments)

// ผู้ดูแลแพลตฟอร์ม: ซ้อนบนกลุ่มเจ้าหน้าที่ แล้วตรวจ role + org พิเศษ
platform := staff.Group("/platform", requirePlatformAdmin())
platform.Post("/orgs/:id/suspend", h.SuspendOrg)

func authSnapshot(ttl time.Duration) fiber.Handler {
    return func(c *fiber.Ctx) error {
        snap, err := snapshots.Get(c.UserContext(), userID(c), ttl)
        switch {
        case err != nil:
            return fiber.NewError(503, "AUTH_STATUS_UNAVAILABLE") // ไม่ใช่ 401
        case snap.Disabled || snap.OrgSuspended:
            return fiber.NewError(401, "ACCOUNT_DISABLED")
        case issuedAt(c).Before(snap.TokenValidAfter):
            return fiber.NewError(401, "SESSION_REVOKED")
        }
        c.Locals("auth", snap) // handler ใช้ role/แผนกจากตรงนี้ ไม่ใช่จาก claims
        return c.Next()
    }
}
```

## 2. ขั้นตอนอัปโหลด

```mermaid
flowchart LR
    U[ไฟล์] --> A[ตรวจสิทธิ์<br/>ACL โฟลเดอร์]
    A --> B[ขนาด + นามสกุล +<br/>ตรวจ magic bytes]
    B --> C[กันซ้ำด้วย SHA-256<br/>ล็อกต่อ org]
    C --> D[ตรวจโควตา<br/>ดิสก์ + Wasabi]
    D --> E[เขียนลงดิสก์<br/>gzip ถ้าเล็กลง ≥5%]
    E --> F[ดึงข้อความ 2,000 ตัวแรก<br/>ไว้ค้นหา]
    F --> G[(INSERT ลง DB)]
    G -->|ล้มเหลว| X[ลบไฟล์,<br/>ไม่หักเครดิต AI]
    G -->|สำเร็จ| H[หักเครดิต AI]
    H --> I[สำรองเบื้องหลัง<br/>ชิ้นใน DB + Wasabi]
```

- ตรวจชนิดไฟล์จาก**ไบต์นำหน้าจริง** ไม่เชื่อนามสกุล DOCX กับ XLSX ใช้ลายเซ็น ZIP ร่วมกัน และ DOC กับ XLS ใช้ OLE ร่วมกัน ตัวตรวจคำนึงถึงเรื่องนี้แล้ว
- อัปเวอร์ชันใหม่ใช้ **optimistic concurrency** client ส่งเลขเวอร์ชันฐานมา ถ้ามีคนบันทึกไปก่อน API ตอบ `409 VERSION_CONFLICT`
- ดูตัวอย่าง PDF และเปิดผ่านลิงก์แชร์จะประทับลายน้ำตัวตนของผู้ดู

## 3. ตัด PDF พร้อมตั้งชื่อด้วย AI

โรงเรียนสแกนใบ รบ. ทั้งห้องเป็น PDF ไฟล์เดียว ขั้นตอนนี้แยกออกเป็นเอกสารรายคน

```mermaid
sequenceDiagram
    participant UI as Angular
    participant API as Go API
    participant AI as Gemini / OCR
    participant DB as MySQL
    UI->>API: อัปโหลด PDF ที่รวมไว้
    API->>DB: ทำเครื่องหมาย "รอตัด" (ซ่อนจากรายการ)
    UI->>API: ขอคำแนะนำการตัด
    API->>AI: ดึงฟิลด์รายหน้า (ขนาน 3 หน้า)
    AI-->>API: รหัสนักเรียน, ชื่อ, ปี, เลขที่เอกสาร
    API-->>UI: เสนอช่วงหน้า + ชื่อไฟล์
    Note over UI: ผู้ใช้ตรวจและแก้ช่วงหน้า/ชื่อ
    UI->>API: ยืนยันตัด (ไม่เกิน 500 ช่วง, ห้ามซ้อนกัน)
    API->>API: compare-and-set: ยังเป็น "รอตัด" อยู่ไหม
    API->>API: ตัดไฟล์, ตรวจซ้ำ + โควตาทุกชิ้น
    API->>DB: INSERT ทุกชิ้นใน transaction เดียว
    API->>DB: หักเครดิตที่จองไว้เฉพาะหน้าที่เก็บจริง
    API-->>UI: 201 (หรือ 409 และไม่มีอะไรเปลี่ยน)
```

- ฟิลด์ตัวตนนักเรียน (เลขบัตรประชาชน วันเกิด) แก้ได้เฉพาะฝ่ายทะเบียนหรือ admin เพราะวันเกิดที่กรอกจะกลายเป็นรหัสล็อกอินของนักเรียน ตามหลักแบ่งแยกหน้าที่
- worker คอยปลดสถานะ "รอตัด" ที่ค้างเกิน 24 ชม. และคืนเครดิตที่จองไว้

## 4. โครงสร้างข้อมูล (แบบย่อ)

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
        string id "doc-<random 16 chars>"
        string org_id
        string folder_id
        string content_hash "SHA-256 original bytes (dedup)"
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

**ธรรมเนียมของฐานข้อมูล**

- **Primary key เป็นสตริงสุ่ม** (`doc-xxxxxxxxxxxxxxxx`) เพราะเคยใช้รหัสสั้นแบบเรียงลำดับแล้วชนกันเมื่อหลายโรงเรียนเขียนพร้อมกัน
- **มี `org_id` ในทุกตารางของโรงเรียน** และใช้ composite index ที่ขึ้นต้นด้วย `org_id`
- **ความสัมพันธ์ควบคุมในโค้ด** (ประกาศ foreign key น้อย) การลบจึงเรียงลูกก่อนแม่ตามลำดับที่มีเทสต์คอยตรวจว่าครบ
- **ความลับและไฟล์ส่วนบุคคลเข้ารหัสขณะจัดเก็บ**ด้วย AES-256-GCM (ค่าขึ้นต้น `enc:v1:`) รหัสผ่าน PIN และ OTP เก็บเป็นแฮช bcrypt
- **ระยะเก็บแชต** เก็บจนเคสปิดจริง (cleared, resolved หรือ cancelled) แล้วเก็บต่ออีก 30–365 วัน (ค่าเริ่มต้น 90) จากนั้น archive เป็น JSON เข้ารหัสแล้วลบแถว ซึ่งรองรับการขอลบข้อมูลตาม PDPA

## 5. งานเบื้องหลัง (Background workers)

| Worker | รอบ | การทำงาน |
|---|---|---|
| ล้างถังขยะ | 24 ชม. | ลบถาวรเอกสารที่อยู่ในถังขยะเกิน 30 วัน (ดิสก์, สำเนาใน DB, ทุกเวอร์ชัน, Wasabi) |
| เก็บแชตตามระยะ | 1 ชม. | archive เคสที่ปิดและพ้นระยะ **เข้ารหัสสำรองก่อน** แล้วจึงลบแถว |
| ล้างงานตัดที่ค้าง | เป็นระยะ | ปลดสถานะ "รอตัด" และคืนเครดิตที่จองไว้หลัง 24 ชม. |
| แจ้งเตือนความเสี่ยงไซเบอร์ | 15 นาที | ให้คะแนนสัญญาณความปลอดภัยและส่งอีเมลถึงผู้ดูแล |
| สรุปการใช้ API | 1 นาที | เขียนตัวนับในหน่วยความจำลง `api_usage_hourly` |
| เติมแฮช / สำรองไฟล์ | ตอนบูต | เติมแฮชที่ขาดและสำรองไฟล์ที่ยังไม่มีสำเนา |

ทุก worker **รันซ้ำได้ผลเหมือนเดิม (idempotent)** รันทันทีตอนบูตเพื่อชดเชยการรีสตาร์ท ข้ามโรงเรียนที่ถูกระงับ และบันทึก audit ในนามผู้ใช้ `system`

## 6. ผังการ deploy

```mermaid
flowchart LR
    subgraph Dev["เครื่องนักพัฒนา (ผม)"]
        SRC[ซอร์สโค้ด]
        FEB[npm run build:firebase<br/>Angular production build]
        BEB[docker build<br/>Go API image]
    end

    subgraph Hosting["Firebase"]
        FH[Firebase Hosting<br/>หน้าเว็บ Angular]
    end

    REG[(Docker Hub<br/>image registry)]

    subgraph Server["เซิร์ฟเวอร์ที่หัวหน้าทีมดูแล"]
        PULL[docker pull + run]
        API[Go API container<br/>dbsetup → server]
        DB[(MySQL / MariaDB)]
    end

    W[(Wasabi S3)]
    U[ผู้ใช้ / เบราว์เซอร์]

    SRC --> FEB -->|firebase deploy| FH
    SRC --> BEB -->|docker push| REG
    REG -->|หัวหน้า pull ไปขึ้นเอง| PULL --> API
    API --> DB
    API --> W
    U --> FH
    U -->|REST / WebSocket| API
```

**ขั้นตอนที่ทำจริง**

1. **Frontend:** build บนเครื่องตัวเองด้วย config สำหรับ Firebase แล้วสั่ง `firebase deploy` ขึ้น Firebase Hosting โดยตรง
2. **Backend:** build เป็น Docker image แล้ว push ขึ้น Docker Hub (ใช้ access token ไม่ใช้รหัสผ่านบัญชี)
3. **หัวหน้าทีม** pull image ไปรันบนเซิร์ฟเวอร์ที่ดูแลเอง ส่วนการตั้งค่าและความลับของ production เป็นหน้าที่ฝั่งเซิร์ฟเวอร์

**สิ่งที่ออกแบบไว้ให้ส่งต่องานแบบนี้ได้ปลอดภัย**

- **image เดียวใช้ได้ทุกที่** ความลับ (กุญแจ JWT, กุญแจเข้ารหัส, ข้อมูลฐานข้อมูล) ส่งเข้าตอนรันผ่าน environment ไม่ฝังใน image จึงส่ง image ให้คนอื่นไปรันได้โดยไม่เปิดเผยความลับ
- **`dbsetup` รันก่อน server ทุกครั้งที่ container เริ่ม** รันซ้ำได้ และสร้างหรือขยาย schema แบบเพิ่มอย่างเดียว ผู้ที่ pull ไปขึ้นจึงไม่ต้องรัน migration เอง
- **ใน production เซิร์ฟเวอร์ไม่ยอมบูต**ถ้า JWT secret เป็นค่าเริ่มต้นหรือซ้ำกัน ตั้งค่าผิดจะรู้ทันทีตอนเริ่ม ไม่ใช่หลังเปิดใช้งาน
- **frontend ต่างโดเมนกับ backend** backend จึงต้องตั้ง CORS ให้ตรงกับโดเมนของ Firebase และต้องเป็น HTTPS ทั้งคู่
- GitHub Actions ใช้ตรวจว่า backend และ frontend build ผ่านทุกครั้งที่ push แต่ไม่ได้ใช้ deploy
