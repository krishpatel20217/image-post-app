# 📦 Database Schema

## User

| Field | Type |
|--------|------|
| username | String |
| email | String |
| password | String |
| profileImage | String |
| followers | ObjectId[] |
| following | ObjectId[] |

---

## Post

| Field | Type |
|--------|------|
| image | String |
| caption | String |
| owner | ObjectId |
| likes | ObjectId[] |
| createdAt | Date |

---

# Relationship

```
User

│

├──── creates ───► Post

│

├──── follows ───► User

│

└──── likes ─────► Post
```