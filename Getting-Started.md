# Getting Started

This guide walks you through setting up ARTHASETU 2.0 on your local machine.

---

## Prerequisites

| Software | Version | Purpose |
|----------|---------|---------|
| Node.js | ≥ 18.0.0 | Runtime |
| npm | ≥ 9.0.0 | Package manager |
| PostgreSQL | ≥ 14 | Primary database |
| Redis | ≥ 7.0 | Caching & sessions |
| Python | ≥ 3.8 | Data analysis scripts |

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-.git
cd Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-
```

### 2. Install Node.js Dependencies

```bash
npm install
```

### 3. Configure Environment

```bash
# Copy config template
cp APP/server/config.example.js APP/server/config.js
```

Edit `APP/server/config.js` with your credentials:

```javascript
module.exports = {
  database: {
    host: 'localhost',
    port: 5432,
    name: 'arthasetu',
    user: 'postgres',
    password: 'your_password'
  },
  redis: {
    host: 'localhost',
    port: 6379
  },
  security: {
    pqcAlgorithm: 'CRYSTALS-Kyber-1024',
    signatureAlgorithm: 'CRYSTALS-Dilithium-87',
    fheScheme: 'BFV',
    differentialPrivacy: { epsilon: 0.1 }
  }
};
```

### 4. Initialize Database

```bash
# Create database
psql -U postgres -c "CREATE DATABASE arthasetu;"

# Run schema
psql -U postgres -d arthasetu -f APP/server/db/schema.sql
```

### 5. Start Redis

```bash
# macOS (Homebrew)
brew services start redis

# Linux
sudo systemctl start redis

# Windows
redis-server
```

### 6. Start the Server

```bash
npm start
```

Server runs at `http://localhost:3000`

---

## Frontend Only (No Server)

To explore the UI without backend:

1. Open `APP/index.html` in any modern browser
2. The application loads locally — no server required
3. Enable **Voice Assistant Mode** for ArthaDoot audio guidance

### Supported Browsers

| Browser | Version |
|---------|---------|
| Google Chrome | ≥ 90 |
| Microsoft Edge | ≥ 90 |
| Mozilla Firefox | ≥ 88 |
| Safari | ≥ 14 |

---

## Data Analysis Setup

For running ML and analysis scripts:

### 1. Install Python Dependencies

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

### 2. Place Dataset

```bash
# Copy your dataset to the project root
cp /path/to/cleaned_data_with_features.csv .
```

### 3. Run Analysis Scripts

```bash
# Exploratory Data Analysis
python "Exploratory Data Analysis/ANALYSIS.py"

# Trust Score ML Pipeline
python "TRUST SCORE ANALYSIS/run_all.py"

# Hypothesis Testing
python "HYPOTHESIS TESTINGS/test_analysis.py"

# Trust-Onboarding Analysis
python "TRUST ONBOARDING ANALYSIS/ANALYSIS.py"

# Construct Trust Indices
python "INDEX CONSTRUCION/construction.py"
```

Outputs are saved to respective `outputs/` directories.

---

## Docker Setup (Optional)

```bash
# Build image
docker build -t arthasetu .

# Run container
docker run -p 3000:3000 arthasetu
```

---

## Verification

After installation, verify everything works:

```bash
# Check Node.js
node --version  # Should be ≥ 18.0.0

# Check PostgreSQL
psql --version  # Should be ≥ 14

# Check Redis
redis-cli ping  # Should return PONG

# Check server
curl http://localhost:3000/health  # Should return OK
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ECONNREFUSED` on PostgreSQL | Ensure PostgreSQL is running: `sudo systemctl status postgresql` |
| `ECONNREFUSED` on Redis | Ensure Redis is running: `redis-cli ping` |
| Port 3000 in use | Change port in `config.js` or kill process: `lsof -i :3000` |
| Python module not found | Install: `pip install -r requirements.txt` |
| Permission denied | Use `sudo` or fix permissions: `chmod +x script.py` |

---

## Next Steps

- [Architecture](Architecture) — Understand the system design
- [API Reference](API-Reference) — Explore the endpoints
- [Trust Scoring](Trust-Scoring) — Learn about the ML pipeline
