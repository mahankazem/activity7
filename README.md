# فعالیت فصل ۷
## Task Manager – Storage Architecture

### هدف پروژه
انتخاب فناوری مناسب برای ذخیره اطلاعات سیستم مدیریت وظایف.

---

### Storage Components

**01. PostgreSQL – Main Database**

محل ذخیره:
- Users
- Projects
- Tasks
- Task Status

**02. Redis – Cache**

محل ذخیره موقت:
- User Sessions
- Frequent Queries
- Temporary Data

**03. File Storage**

محل ذخیره:
- تصاویر
- فایل‌های پیوست
- مستندات پروژه

---

### Architecture Diagram

```mermaid
flowchart TB
    APP[Task Manager]
    APP --> DB[(PostgreSQL)]
    APP --> CACHE[(Redis)]
    APP --> FILES[File Storage]
```

### چرا این فناوری‌ها؟

| فناوری | دلیل |
|---|---|
| PostgreSQL | مدیریت روابط و داده‌های دائمی |
| Redis | سرعت بالا در دسترسی به اطلاعات موقت |
| File Storage | نگهداری جداگانه فایل‌ها |

### نتیجه‌گیری

با استفاده از PostgreSQL، Redis و File Storage می‌توان اطلاعات اصلی، داده‌های موقت و فایل‌های پروژه را به شکل جداگانه و منظم مدیریت کرد.
