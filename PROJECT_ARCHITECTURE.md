# 🏗 Project Architecture

```
Browser
    │
    ▼
Express Server
    │
    ├──────────────┐
    │              │
    ▼              ▼
Controllers    Authentication
    │
    ▼
Services
    │
    ▼
ImageKit Upload
    │
    ▼
MongoDB
```

---

## Folder Responsibilities

### routes/

Contains all API endpoints.

---

### controllers/

Handles request processing.

---

### middleware/

Authentication middleware.

---

### models/

MongoDB schemas.

---

### config/

Database connection.

---

### utils/

Helper functions.

---

## Request Flow

```
User Uploads Image

↓

Multer

↓

Controller

↓

ImageKit

↓

MongoDB

↓

Response
```