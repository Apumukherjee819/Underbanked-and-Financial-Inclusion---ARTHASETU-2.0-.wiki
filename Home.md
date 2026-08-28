# ARTHASETU 2.0 Wiki

> **Adaptive Financial Inclusion Platform for Credit-Invisible Gig Workers**

Welcome to the ARTHASETU 2.0 wiki! This documentation covers everything you need to know about building, deploying, and contributing to the platform.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Setup guide, prerequisites, installation |
| [Architecture](Architecture) | System design, 10-layer security, tech stack |
| [API Reference](API-Reference) | Endpoint documentation, request/response |
| [Trust Scoring](Trust-Scoring) | ML pipeline, indices, hypothesis testing |
| [Contributing](Contributing) | How to contribute, code standards |

---

## What is ARTHASETU 2.0?

ARTHASETU 2.0 is a digital financial literacy, assessment, and training platform designed for first-time financial users, informal-sector workers, and underbanked individuals. It adapts its interface, guidance, and pacing dynamically using a statistical user-profiling engine.

### Key Metrics

| Metric | Value |
|--------|-------|
| ML Accuracy | 99.5% (XGBoost) |
| Dataset | 50,000 gig worker records |
| Features | 67 variables |
| Languages | 6+ Indian languages |
| Security Layers | 10 (Post-Quantum) |

---

## The Problem

India's gig economy employs millions of food delivery riders, ride-hailing drivers, and freelancers. Yet these workers remain **credit-invisible**:

- No formal credit history → Banks reject loan applications
- No credit score → Cannot access affordable credit
- Reliance on informal lenders → Trapped in debt cycles
- Low digital literacy → Cannot navigate traditional banking apps
- Language barriers → Most apps are English-only
- Trust deficit → Fear of data misuse and fraud

---

## Our Solution

ARTHASETU 2.0 introduces **4 composite indices** that transform alternative data into actionable trust signals:

| Index | What It Measures |
|-------|------------------|
| **Financial Literacy Index (FLI)** | Understanding of interest rates, PIN security, savings |
| **Digital Confidence Index (DCI)** | Hands-on digital skills (keypad, drag-drop, swipe) |
| **Trust & Reliability Index (TRI)** | Bill payments, rental history, social obligations |
| **Composite Trust Score (CTS)** | Weighted combination → pathway assignment |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT (Browser)                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐               │
│  │   HTML   │  │   CSS    │  │    JS    │               │
│  │ Semantic │  │Glassmorph│  │State Mach│               │
│  └──────────┘  └──────────┘  └──────────┘               │
│                    ↓ HTTPS ↓                            │
├─────────────────────────────────────────────────────────┤
│                  EXPRESS SERVER                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │  10-Layer Security Architecture                  │   │
│  │  TLS 1.3 → Rate Limit → Sanitize → PQC → ZKP     │   │
│  │  → FHE → DP → Audit → Federated → Isolation      │   │
│  └──────────────────────────────────────────────────┘   │
│                    ↓                                    │
├─────────────────────────────────────────────────────────┤
│                   DATABASE                              │
│  ┌──────────────┐  ┌──────────────┐                     │
│  │  PostgreSQL  │  │    Redis     │                     │
│  │  Primary DB  │  │Cache/Sessions│                     │
│  └──────────────┘  └──────────────┘                     │
└─────────────────────────────────────────────────────────┘
```

---

## Feature Highlights

### Adaptive Onboarding (11 Steps)

1. Language & Voice Selection (6+ languages)
2. "Know Me" Profiling
3. Financial Literacy Quiz
4. Digital Confidence Tasks
5. Trust & Safety Concerns
6. Reliability Assessment
7. Adaptive Pathway Selection
8. Safe Finance Lab
9. Outcome Measurement
10. UX Feedback
11. State Reset

### Safe Finance Lab

- **Practice Payment** — Simulated UPI transfer with PIN entry
- **Fraud Detector** — Flag SMS as SAFE or SPAM
- **Loan Comparator** — Flat vs. reducing interest rates
- **Budget Planner** — Budgeting under irregular income

### Post-Quantum Security

- CRYSTALS-Kyber-1024 (Key Encapsulation)
- CRYSTALS-Dilithium-87 (Digital Signatures)
- BFV (Fully Homomorphic Encryption)
- Halo2 (Zero-Knowledge Proofs)
- Differential Privacy (ε = 0.1)

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML5, CSS3, JavaScript ES6+ |
| Backend | Node.js, Express |
| Database | PostgreSQL, Redis |
| Security | CRYSTALS-Kyber, Dilithium, BFV, Halo2 |
| ML | XGBoost, Scikit-learn, Pandas |
| Tools | Docker, GitHub Actions |

---

## Next Steps

- **New here?** Start with [Getting Started](Getting-Started)
- **Want to understand the system?** Read [Architecture](Architecture)
- **Need API docs?** See [API Reference](API-Reference)
- **Curious about ML?** Check [Trust Scoring](Trust-Scoring)
- **Want to contribute?** Read [Contributing](Contributing)

---

## Support

- **Issues:** [GitHub Issues](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/issues)
- **Security:** [Security Policy](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/blob/main/SECURITY.md)
- **Email:** arpanmukherjee0710@gmail.com

---

*Built for Smart India Hackathon 2026 — Track 1: Financial Inclusion for the Underbanked*
