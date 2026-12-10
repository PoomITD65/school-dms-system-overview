🇹🇭 ภาษาไทย | [🇬🇧 English](architecture.en.md)

# เจาะลึกสถาปัตยกรรม

[← กลับไปหน้า README](../README.md)

## 1. วงจรชีวิตของคำขอ (Request lifecycle)

ทุกคำขอต้องผ่านชุด middleware ที่เรียงลำดับตายตัวก่อนถึงตรรกะธุรกิจ แต่ละด่านทำหน้าที่เดียว (defense in depth) และลำดับของด่านมีผลต่อผลลัพธ์

```mermaid
flowchart TD
    R[HTTP request] --> P1[กัน panic]
    P1 --> P2[บันทึก log คำขอ]
    P2 --> P3[Security headers<br/>ตามแนว OWASP]
    P3 --> P4[CORS allow-list]
    P4 --> P5[จำกัดขนาด body 25 MB]
    P5 --> G{กลุ่ม route}
    G -->|สาธารณะ| PUB[Landing, branding,<br/>endpoint ล็อกอิน]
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
    Dev[git push] --> GH[GitHub Actions]
    GH -->|go build + vet| IMG[Docker image → GHCR<br/>tag: branch, sha-xxxxxxx]
    GH -->|ng build| FE[Static bundle]
    FE --> HOST[Firebase Hosting / CDN]
    IMG --> VM[Docker host<br/>dbsetup → server]
    VM --> DB[(Managed MySQL)]
    VM --> W[(Wasabi)]
    subgraph OnPrem["ทางเลือกติดตั้งในโรงเรียน"]
        NG[nginx container<br/>/api → backend:8001<br/>WS upgrade, body 25 MB]
    end
```

- `dbsetup` รันก่อน server ทุกครั้งที่ container เริ่ม รันซ้ำได้ และสร้างหรือขยาย schema แบบเพิ่มอย่างเดียว
- ความลับส่งเข้าตอนรัน ไม่ฝังใน image ใน production เซิร์ฟเวอร์**ไม่ยอมบูต**ถ้า JWT secret เป็นค่าเริ่มต้นหรือซ้ำกัน
- อ้างอิง image ด้วย tag `sha-` เพื่อย้อนเวอร์ชันได้
