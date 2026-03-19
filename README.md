# 🚀 GoRest API Testing – Postman Collection

A comprehensive **API test suite for GoRest API (v2)** built using Postman, focusing on **authentication validation, functional testing, rate limiting, and full CRUD lifecycle verification**.

📦 Collection: GoRest API Testing.postman_collection.json

---

## 📌 Overview

This project demonstrates a **QC-oriented API testing approach**, including:

- Authentication validation (token-based)
- Functional and edge-case testing
- Rate limiting verification
- Full CRUD lifecycle validation
- Data-driven testing with Postman scripts
- Clean setup and teardown strategy

---

## ⚠️ Scope Clarification

| Area            | Status |
|-----------------|--------|
| Authentication  | ✅ Covered |
| Authorization   | ❌ Not applicable |

> GoRest API does not implement role-based access control, so **authorization testing is intentionally excluded**.

---

## 🧪 Test Coverage

### 🔐 Authentication Testing

Validates API behavior under different token conditions:

- ✅ Valid token → success
- ❌ Missing token → unauthorized
- ❌ Expired token → unauthorized
- ❌ Deleted token → unauthorized
- ❌ Malformed token → unauthorized

**Endpoints covered:**
- `POST /users`
- `GET /users`
- `GET /users/{id}`
- `PUT /users/{id}`
- `PATCH /users/{id}`
- `DELETE /users/{id}`

---

### ⚙️ Functional Testing

Validates correctness of API behavior with valid and edge-case inputs:

- Boundary testing (e.g. name length)
- Field variations (gender, status)
- Duplicate handling (email uniqueness)
- Additional/unexpected fields

---

### 🚦 Rate Limiting

Validates API throttling behavior:

- Rapid request execution
- Detection of rate limit responses (e.g. `429`)
- Header/response validation (if available)

---

### 🔄 CRUD Lifecycle Validation

Each user resource is verified through:

1. Create user
2. Retrieve user
3. Update user (PUT/PATCH)
4. Delete user
5. Verify deletion (404)

---

### 🧹 Setup & Teardown

- **Setup**
  - Clears previous test variables
  - Ensures test isolation

- **Teardown**
  - Deletes created data
  - Verifies resource removal

---

## 🧠 Testing Strategy

### Data-Driven Testing

Test cases are stored in collection variables and executed dynamically:

```javascript
pm.execution.setNextRequest()
```

---

### Schema Validation

- Centralized schemas:
  - `userSchema`
  - `errorSchema`

- Ensures API contract consistency

---

### Stateful Testing

- Uses dynamic variables:
  - `userId`
  - `userEmail`
  - `userName`

- Enables chaining requests and validating persistence

---

## ⚙️ Environment Setup

Configure the following variables in Postman:

| Variable        | Description |
|----------------|------------|
| `baseUrl`       | API base URL |
| `api_v2`        | API version path |
| `userPath`      | Users endpoint |
| `validToken`    | Valid access token |
| `expiredToken`  | Expired token |
| `deletedToken`  | Revoked token |

---

## ▶️ How to Run

### Option 1: Postman

1. Import the collection
2. Set environment variables
3. Run via **Collection Runner**

---

### Option 2: Newman (CLI)

```bash
newman run GoRest\ API\ Testing.postman_collection.json -e environment.json
```

---

## 🌟 QC Highlights

- Clear separation of **Authentication vs Functional testing**
- Strong **negative test coverage**
- Includes **rate limiting tests**
- Full **CRUD lifecycle validation**
- Clean **setup & teardown design**
- Scalable **data-driven approach**

---

## ⚠️ Limitations

- No authorization testing (API limitation)
- Depends on external GoRest API availability
- Public API → possible instability or data conflicts

---

## 📌 Notes

- Randomized data is used to prevent duplication issues
- Tests are designed to be repeatable and isolated