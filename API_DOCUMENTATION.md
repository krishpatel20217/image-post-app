# 📚 API Documentation

## Base URL

```
http://localhost:3000
```

---

# Authentication

Authentication is handled using JWT stored in HTTP-only cookies.

Protected routes require a valid authentication cookie.

---

# User Routes

## Register

**POST**

```
/register
```

### Request Body

```json
{
  "username": "krish",
  "email": "krish@example.com",
  "password": "123456"
}
```

### Success Response

```json
{
  "message": "User registered successfully"
}
```

---

## Login

**POST**

```
/login
```

### Request

```json
{
  "email":"krish@example.com",
  "password":"123456"
}
```

---

## Logout

**GET**

```
/logout
```

---

# Post Routes

## Create Post

**POST**

```
/post/create
```

### Body

```
multipart/form-data
```

| Field | Type |
|--------|------|
| image | File |
| caption | String |

---

## Get Feed

**GET**

```
/post/feed
```

Returns all posts.

---

## Like Post

**POST**

```
/post/:id/like
```

---

## Delete Post

**DELETE**

```
/post/:id
```

---

# Profile Routes

## Get Profile

```
GET /profile
```

---

## Update Profile

```
PUT /profile
```

---

# Error Responses

| Status | Meaning |
|---------|----------|
|200|Success|
|201|Created|
|400|Bad Request|
|401|Unauthorized|
|404|Not Found|
|500|Internal Server Error|