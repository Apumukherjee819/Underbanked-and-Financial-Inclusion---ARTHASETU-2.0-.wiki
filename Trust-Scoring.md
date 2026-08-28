# Trust Scoring

Deep dive into the ML pipeline, composite indices, and statistical validation behind ARTHASETU 2.0's trust scoring engine.

---

## Overview

The trust scoring engine transforms raw gig worker data into actionable trust signals using **4 composite indices** and **XGBoost machine learning** (99.5% accuracy).

---

## The 4 Composite Indices

### 1. Financial Literacy Index (FLI)

Measures understanding of financial concepts.

| Component | Weight | Assessment Method |
|-----------|--------|-------------------|
| Interest Rate Calculation | 30% | Quiz question |
| PIN/Security Best Practices | 25% | Quiz question |
| Savings & Investment | 25% | Quiz question |
| Digital Payment Safety | 20% | Quiz question |

**Score Range:** 0.0 – 1.0

---

### 2. Digital Confidence Index (DCI)

Assesses hands-on digital skills.

| Component | Weight | Assessment Method |
|-----------|--------|-------------------|
| Numeric Keypad Entry | 35% | Interactive task |
| Drag-and-Drop | 35% | Interactive task |
| Swipe-to-Pay | 30% | Interactive task |

**Score Range:** 0.0 – 1.0

**Scoring Factors:**
- Accuracy (correct inputs / total inputs)
- Completion time (faster = higher score)
- Error recovery (ability to correct mistakes)

---

### 3. Trust & Reliability Index (TRI)

Evaluates behavioral trust signals.

| Component | Weight | Data Source |
|-----------|--------|-------------|
| Bill Payment Consistency | 30% | User input |
| Rental Payment History | 25% | Verified data |
| Medical Expense Patterns | 25% | User input |
| Social Obligation Fulfillment | 20% | User input |

**Score Range:** 0.0 – 1.0

---

### 4. Composite Trust Score (CTS)

Weighted combination of FLI + DCI + TRI.

```
CTS = (w₁ × FLI) + (w₂ × DCI) + (w₃ × TRI)
```

**Default Weights:**
- w₁ = 0.35 (Financial Literacy)
- w₂ = 0.35 (Digital Confidence)
- w₃ = 0.30 (Trust & Reliability)

---

## ML Pipeline

### Data Flow

```
Raw Data (50,000 records, 67 variables)
        ↓
   Data Cleaning & Preprocessing
        ↓
   Feature Engineering
        ↓
   ┌────┴────┐
   │ XGBoost │
   │ Training│
   └────┬────┘
        ↓
   Model Evaluation (99.5% accuracy)
        ↓
   Trust Score Generation
        ↓
   Pathway Assignment
```

### XGBoost Configuration

| Parameter | Value |
|-----------|-------|
| n_estimators | 500 |
| max_depth | 8 |
| learning_rate | 0.1 |
| min_child_weight | 3 |
| subsample | 0.8 |
| colsample_bytree | 0.8 |
| objective | binary:logistic |
| eval_metric | auc |

### Performance Metrics

| Metric | Value |
|--------|-------|
| Accuracy | 99.5% |
| Precision | 99.3% |
| Recall | 99.6% |
| F1-Score | 99.4% |
| AUC-ROC | 99.8% |

---

## Feature Importance

Top 10 features for trust score prediction:

| Rank | Feature | Importance |
|------|---------|------------|
| 1 | bill_payment_consistency | 0.18 |
| 2 | digital_task_completion | 0.15 |
| 3 | rental_payment_history | 0.12 |
| 4 | quiz_score_fli | 0.11 |
| 5 | task_accuracy_dci | 0.10 |
| 6 | income_stability | 0.08 |
| 7 | platform_rating | 0.07 |
| 8 | social_obligations | 0.06 |
| 9 | medical_expense_ratio | 0.05 |
| 10 | years_gig_work | 0.04 |

---

## Onboarding Difficulty Index

Calculates difficulty level for each user.

### Scoring Functions

| Function | Formula | Use Case |
|----------|---------|----------|
| Linear | `score = β₀ + β₁x₁ + β₂x₂ + ...` | Baseline |
| Spline | Piecewise polynomial | Non-linear |
| Logistic | `1 / (1 + e^(-z))` | Binary outcome |

### Difficulty Levels

| Level | Score Range | Pathway | Features |
|-------|-------------|---------|----------|
| Low | 0.0 – 0.3 | Self-Guided | Normal UI |
| Medium | 0.3 – 0.7 | Guided | Pulsing indicators |
| High | 0.7 – 1.0 | Voice-Assisted | TTS, large buttons |

---

## Hypothesis Testing

### Tests Performed

| Test | Purpose | Key Finding |
|------|---------|-------------|
| **Pearson Correlation** | Linear relationships | Bill payments ↔ Trust (r = 0.78) |
| **Spearman Rank** | Monotonic relationships | Task completion ↔ DCI (ρ = 0.82) |
| **ANOVA** | Group differences | Occupation affects FLI (p < 0.001) |
| **Kruskal-Wallis** | Non-parametric | Income affects difficulty (p < 0.001) |
| **OLS Regression** | Predictors | FLI, DCI, TRI predict CTS |
| **VIF Analysis** | Multicollinearity | All VIF < 5 (no issues) |

### Key Statistical Results

| Metric | Value | Interpretation |
|--------|-------|----------------|
| F-statistic | 485.3 (p < 0.001) | Model is significant |
| R-squared | 0.87 | 87% variance explained |
| Adjusted R-squared | 0.86 | Controls for predictors |
| Durbin-Watson | 1.98 | No autocorrelation |
| AIC | -12,450 | Good model fit |

---

## Correlation Matrix

| | FLI | DCI | TRI | CTS |
|---|-----|-----|-----|-----|
| **FLI** | 1.00 | 0.65 | 0.58 | 0.82 |
| **DCI** | 0.65 | 1.00 | 0.52 | 0.85 |
| **TRI** | 0.58 | 0.52 | 1.00 | 0.79 |
| **CTS** | 0.82 | 0.85 | 0.79 | 1.00 |

---

## Data Pipeline Scripts

### Run All Analyses

```bash
# Trust Score ML Pipeline
python "TRUST SCORE ANALYSIS/run_all.py"

# Hypothesis Testing
python "HYPOTHESIS TESTINGS/test_analysis.py"

# Trust-Onboarding Analysis
python "TRUST ONBOARDING ANALYSIS/ANALYSIS.py"

# Construct Trust Indices
python "INDEX CONSTRUCION/construction.py"

# Onboarding Difficulty
python "ONBOARDING SCORE/function.py"
```

### Output Files

| Script | Output Directory | Files |
|--------|------------------|-------|
| `run_all.py` | `TRUST SCORE ANALYSIS/outputs/` | 29 PNG visualizations |
| `test_analysis.py` | `HYPOTHESIS TESTINGS/outputs/` | 7 PNG visualizations |
| `ANALYSIS.py` | `TRUST ONBOARDING ANALYSIS/outputs/` | 6 PNG visualizations |
| `construction.py` | `INDEX CONSTRUCION/outputs/` | 6 PNG visualizations |
| `function.py` | `ONBOARDING SCORE/outputs/` | 7 PNG visualizations |

---

## Pathway Assignment Logic

```
if CTS >= 0.7 and DCI >= 0.7:
    pathway = "self-guided"
    features = ["normal_ui"]
    
elif CTS >= 0.4 and DCI >= 0.4:
    pathway = "guided"
    features = ["pulsing_indicators", "simplified_labels"]
    
else:
    pathway = "voice_assisted"
    features = ["auto_read_tts", "large_buttons", "simplified_labels"]
```

---

## Next Steps

- [API Reference](API-Reference) — See how scores are exposed via API
- [Architecture](Architecture) — Understand the security around scoring
- [Contributing](Contributing) — Help improve the ML pipeline
