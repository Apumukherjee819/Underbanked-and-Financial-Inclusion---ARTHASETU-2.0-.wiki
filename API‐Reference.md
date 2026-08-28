# API Reference

Complete documentation for all ARTHASETU 2.0 API endpoints.

---

## Base URL

```
http://localhost:3000/api/v1
```

---

## Authentication

All endpoints require a valid JWT token in the `Authorization` header:

```
Authorization: Bearer <token>
```

---

## Endpoints

### Onboarding

#### POST `/api/v1/onboard`

Start a new onboarding session.

**Request:**
```json
{
  "userId": "user_123",
  "language": "en",
  "deviceInfo": {
    "platform": "mobile",
    "browser": "chrome"
  }
}
```

**Response (201 Created):**
```json
{
  "sessionId": "sess_abc123",
  "userId": "user_123",
  "status": "active",
  "currentStep": 1,
  "createdAt": "2026-08-28T10:00:00Z"
}
```

---

#### GET `/api/v1/onboard/:sessionId`

Get onboarding session status.

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "userId": "user_123",
  "status": "active",
  "currentStep": 4,
  "completedSteps": [1, 2, 3],
  "scores": {
    "fli": null,
    "dci": null,
    "tri": null
  }
}
```

---

### Financial Literacy Quiz

#### POST `/api/v1/quiz/submit`

Submit financial literacy quiz answers.

**Request:**
```json
{
  "sessionId": "sess_abc123",
  "answers": {
    "interestRate": 8,
    "pinSecurity": 10,
    "savingsKnowledge": 7,
    "digitalSafety": 9
  }
}
```

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "fliScore": 0.83,
  "breakdown": {
    "interestRate": 0.8,
    "pinSecurity": 1.0,
    "savingsKnowledge": 0.7,
    "digitalSafety": 0.9
  },
  "recommendation": "Strong financial literacy. Proceed to digital confidence assessment."
}
```

---

### Digital Confidence Tasks

#### POST `/api/v1/task/submit`

Submit digital confidence task results.

**Request:**
```json
{
  "sessionId": "sess_abc123",
  "tasks": {
    "keypad": {
      "accuracy": 0.95,
      "completionTime": 12.5,
      "errors": 1
    },
    "dragDrop": {
      "accuracy": 0.88,
      "completionTime": 18.2,
      "errors": 2
    },
    "swipe": {
      "accuracy": 0.92,
      "completionTime": 8.7,
      "errors": 0
    }
  }
}
```

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "dciScore": 0.89,
  "breakdown": {
    "keypad": 0.95,
    "dragDrop": 0.88,
    "swipe": 0.92
  },
  "pathway": "guided"
}
```

---

### Trust Analysis

#### POST `/api/v1/trust/analyze`

Analyze trust signals from user behavior.

**Request:**
```json
{
  "sessionId": "sess_abc123",
  "trustSignals": {
    "billPaymentConsistency": 0.92,
    "rentalHistory": "verified",
    "medicalExpenses": 0.85,
    "socialObligations": "active"
  }
}
```

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "triScore": 0.82,
  "breakdown": {
    "billPayments": 0.92,
    "rentalHistory": 0.80,
    "medicalExpenses": 0.85,
    "socialObligations": 0.70
  },
  "trustLevel": "high"
}
```

---

### Trust Score

#### GET `/api/v1/score/:sessionId`

Get composite trust score for a session.

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "trustScore": 0.847,
  "indices": {
    "fli": 0.83,
    "dci": 0.89,
    "tri": 0.82
  },
  "pathway": "guided",
  "recommendation": "Moderate digital confidence detected. Recommended: Guided Pathway with focus on financial product education.",
  "certificateEligible": true
}
```

---

### Pathway Assignment

#### POST `/api/v1/pathway/assign`

Assign adaptive pathway based on trust score.

**Request:**
```json
{
  "sessionId": "sess_abc123"
}
```

**Response (200 OK):**
```json
{
  "sessionId": "sess_abc123",
  "pathway": "guided",
  "features": {
    "pulsingIndicators": true,
    "simplifiedLabels": false,
    "autoReadTTS": false,
    "largeButtons": false
  },
  "reason": "Moderate digital confidence (DCI: 0.89)"
}
```

---

### Encryption

#### POST `/api/v1/encrypt`

Encrypt data using Fully Homomorphic Encryption.

**Request:**
```json
{
  "data": {
    "income": 25000,
    "expenses": 18000
  },
  "operation": "compute_ratio"
}
```

**Response (200 OK):**
```json
{
  "encryptedData": "enc_a1b2c3d4e5f6...",
  "operationId": "op_xyz789",
  "status": "encrypted"
}
```

---

### Zero-Knowledge Proof

#### POST `/api/v1/zkp/verify`

Verify a zero-knowledge proof.

**Request:**
```json
{
  "proofType": "age_verification",
  "proof": "zkp_proof_data_here...",
  "publicInputs": {
    "minimumAge": 18
  }
}
```

**Response (200 OK):**
```json
{
  "verified": true,
  "proofType": "age_verification",
  "result": "User is above 18",
  "verificationTime": 45
}
```

---

### Audit Logs

#### GET `/api/v1/audit/logs`

Retrieve audit logs (admin only).

**Query Parameters:**
- `sessionId` — Filter by session
- `eventType` — Filter by event type
- `limit` — Max results (default: 100)
- `offset` — Pagination offset

**Response (200 OK):**
```json
{
  "logs": [
    {
      "id": "log_001",
      "sessionId": "sess_abc123",
      "eventType": "trust_score_calculated",
      "timestamp": "2026-08-28T10:30:00Z",
      "metadata": {
        "trustScore": 0.847,
        "pathway": "guided"
      }
    }
  ],
  "total": 150,
  "limit": 100,
  "offset": 0
}
```

---

## Error Responses

### 400 Bad Request

```json
{
  "error": "bad_request",
  "message": "Invalid input data",
  "details": {
    "field": "sessionId",
    "issue": "Required field missing"
  }
}
```

### 401 Unauthorized

```json
{
  "error": "unauthorized",
  "message": "Invalid or missing authentication token"
}
```

### 403 Forbidden

```json
{
  "error": "forbidden",
  "message": "Insufficient permissions"
}
```

### 404 Not Found

```json
{
  "error": "not_found",
  "message": "Session not found"
}
```

### 429 Rate Limited

```json
{
  "error": "rate_limited",
  "message": "Too many requests",
  "retryAfter": 900
}
```

### 500 Internal Server Error

```json
{
  "error": "internal_error",
  "message": "An unexpected error occurred"
}
```

---

## Rate Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| `/api/v1/onboard` | 10 requests | 15 minutes |
| `/api/v1/quiz/submit` | 20 requests | 15 minutes |
| `/api/v1/task/submit` | 20 requests | 15 minutes |
| `/api/v1/trust/analyze` | 10 requests | 15 minutes |
| `/api/v1/score/:id` | 50 requests | 15 minutes |
| `/api/v1/encrypt` | 10 requests | 15 minutes |
| `/api/v1/zkp/verify` | 10 requests | 15 minutes |

---

## Next Steps

- [Architecture](Architecture) — Understand the security layers
- [Trust Scoring](Trust-Scoring) — Learn how scores are calculated
- [Contributing](Contributing) — Help improve the API
