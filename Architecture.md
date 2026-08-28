# Architecture

This page details the system design, 10-layer security architecture, and technology stack of ARTHASETU 2.0.

---

## System Overview

ARTHASETU 2.0 follows a **three-tier architecture** with security woven into every layer:

```
┌─────────────────────────────────────────────────────────┐
│                    PRESENTATION                         │
│         HTML5 + CSS3 (Glassmorphism) + JS               │
│              Web Speech API (TTS)                       │
├─────────────────────────────────────────────────────────┤
│                    APPLICATION                          │
│         Express.js + 10 Security Layers                 │
│      PQC │ ZKP │ FHE │ DP │ Audit │ Federated           │
├─────────────────────────────────────────────────────────┤
│                      DATA                               │
│         PostgreSQL (Primary) + Redis (Cache)            │
│              Structured Logging                         │
└─────────────────────────────────────────────────────────┘
```

---

## 10-Layer Security Architecture

| Layer | Component | Technology | Purpose |
|-------|-----------|------------|---------|
| 1 | **TLS 1.3 + Certificate Pinning** | Node.js TLS | Transport security |
| 2 | **Rate Limiting** | express-rate-limit | DDoS protection |
| 3 | **Input Sanitization** | Validator.js | XSS/injection prevention |
| 4 | **Post-Quantum Cryptography** | CRYSTALS-Kyber-1024 / Dilithium-87 | Quantum-resistant encryption & signatures |
| 5 | **Zero-Knowledge Proofs** | Halo2 library | Age/residency verification without data exposure |
| 6 | **Fully Homomorphic Encryption** | BFV scheme | Compute on encrypted data |
| 7 | **Differential Privacy** | ε=0.1 | Privacy-preserving analytics |
| 8 | **Audit Logging** | Structured JSON logs | Immutable security event trail |
| 9 | **Federated Learning** | N+1 mockup | Model training without centralizing data |
| 10 | **Network Isolation** | Docker + VPC | Microservice containment |

### Layer Details

#### Layer 1: TLS 1.3 + Certificate Pinning
- All communication encrypted with TLS 1.3
- Certificate pinning prevents MITM attacks
- HSTS headers enforced

#### Layer 2: Rate Limiting
- 100 requests per 15 minutes per IP
- Progressive backoff for repeated violations
- Redis-backed distributed limiting

#### Layer 3: Input Sanitization
- All inputs validated with Validator.js
- SQL parameterized queries
- XSS output encoding

#### Layer 4: Post-Quantum Cryptography
- **CRYSTALS-Kyber-1024**: Key encapsulation (quantum-resistant)
- **CRYSTALS-Dilithium-87**: Digital signatures
- Future-proof against quantum computers

#### Layer 5: Zero-Knowledge Proofs
- **Halo2** library for ZK-SNARKs
- Verify age/residency without exposing data
- KZG commitments for proof verification

#### Layer 6: Fully Homomorphic Encryption
- **BFV (Brakerski/Fan-Vercauteren)** scheme
- Parameters: τ=6, logN=15, logQ=43
- Compute on encrypted data without decryption

#### Layer 7: Differential Privacy
- ε = 0.1 (strong privacy guarantee)
- Laplace noise injection
- Aggregate analytics without individual exposure

#### Layer 8: Audit Logging
- Structured JSON logs
- Immutable append-only storage
- Security event correlation

#### Layer 9: Federated Learning
- N+1 architecture mockup
- Model updates without centralizing data
- Differential privacy applied to gradients

#### Layer 10: Network Isolation
- Docker containerization
- VPC network segmentation
- Service-to-service authentication

---

## Post-Quantum Algorithms

| Algorithm | Parameter Set | Use Case |
|-----------|---------------|----------|
| CRYSTALS-Kyber-1024 | Kyber-1024 | Key encapsulation |
| CRYSTALS-Dilithium-87 | Dilithium-87 | Digital signatures |
| BFV | τ=6, logN=15, logQ=43 | Homomorphic computation |
| Halo2 | KZG commitments | Zero-knowledge proofs |

---

## Data Flow

### Onboarding Flow

```
User → Language Selection → Profiling → Quiz → Tasks → Trust Analysis
  ↓                                                          ↓
  └──────────── Pathway Assignment ← Composite Trust Score ←─┘
                       ↓
              ┌────────┴────────┐
              │   Self-Guided   │
              │     Guided      │
              │ Voice-Assisted  │
              └────────┬────────┘
                       ↓
              Safe Finance Lab → Certificate
```

### Trust Score Calculation

```
Raw Data (67 variables)
        ↓
   Data Cleaning
        ↓
   Feature Engineering
        ↓
   ┌────┴────┐
   │  FLI    │  Financial Literacy Index
   │  DCI    │  Digital Confidence Index
   │  TRI    │  Trust & Reliability Index
   └────┬────┘
        ↓
   Composite Trust Score (CTS)
        ↓
   Pathway Assignment
```

---

## Tech Stack

### Frontend

| Technology | Purpose |
|------------|---------|
| HTML5 | Semantic structure |
| CSS3 | Glassmorphism design, responsive layout |
| JavaScript ES6+ | State machine, game loops, TTS |

### Backend

| Technology | Purpose |
|------------|---------|
| Node.js | Runtime |
| Express.js | Web framework |
| PostgreSQL | Primary database |
| Redis | Caching & sessions |

### Security

| Technology | Purpose |
|------------|---------|
| CRYSTALS-Kyber-1024 | Post-quantum key encapsulation |
| CRYSTALS-Dilithium-87 | Post-quantum signatures |
| BFV (FHE) | Fully homomorphic encryption |
| Halo2 | Zero-knowledge proofs |
| Differential Privacy | ε = 0.1 |

### Machine Learning

| Technology | Purpose |
|------------|---------|
| XGBoost | Gradient boosting classifier |
| Scikit-learn | Data preprocessing & evaluation |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib / Seaborn | Visualization |

### Tools

| Technology | Purpose |
|------------|---------|
| Docker | Containerization |
| GitHub Actions | CI/CD (planned) |

---

## Database Schema

### Core Tables

| Table | Purpose |
|-------|---------|
| `users` | User profiles and authentication |
| `onboarding_sessions` | Session tracking |
| `trust_scores` | Calculated trust scores |
| `audit_logs` | Security event logs |
| `quiz_responses` | Financial literacy answers |
| `task_results` | Digital confidence tasks |
| `trust_signals` | Behavioral trust data |

### Relationships

```
users (1) ──── (N) onboarding_sessions
onboarding_sessions (1) ──── (N) quiz_responses
onboarding_sessions (1) ──── (N) task_results
onboarding_sessions (1) ──── (1) trust_scores
users (1) ──── (N) audit_logs
```

---

## Performance Targets

| Metric | Target |
|--------|--------|
| API Response Time | < 200ms |
| Trust Score Calculation | < 500ms |
| Database Query Time | < 50ms |
| Uptime | 99.9% |
| Concurrent Users | 10,000+ |

---

## Security Considerations

- **Data at Rest**: AES-256 encryption
- **Data in Transit**: TLS 1.3
- **Authentication**: JWT with refresh tokens
- **Authorization**: Role-based access control
- **Logging**: All security events logged
- **Monitoring**: Real-time alerting on anomalies

---

## Next Steps

- [API Reference](API-Reference) — Explore the endpoints
- [Trust Scoring](Trust-Scoring) — Learn about the ML pipeline
- [Contributing](Contributing) — Help improve the architecture
