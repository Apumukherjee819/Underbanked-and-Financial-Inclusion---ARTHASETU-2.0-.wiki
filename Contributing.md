# Contributing

Thank you for your interest in contributing to ARTHASETU 2.0! This guide covers everything you need to get started.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Issue Guidelines](#issue-guidelines)
- [Community](#community)

---

## Code of Conduct

We follow the [Contributor Covenant Code of Conduct](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/blob/main/CODE_OF_CONDUCT.md). By participating, you agree to uphold these standards:

- Be respectful and inclusive
- Focus on constructive feedback
- Prioritize the community's well-being
- Show empathy towards other contributors

---

## Getting Started

### 1. Fork the Repository

```bash
# Click "Fork" on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-.git
cd Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-
```

### 2. Set Up Remote

```bash
# Add original repo as upstream
git remote add upstream https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-.git

# Verify remotes
git remote -v
```

### 3. Create a Branch

```bash
# Sync with upstream
git fetch upstream
git checkout main
git merge upstream/main

# Create feature branch
git checkout -b feature/your-feature-name
```

### 4. Install Dependencies

```bash
npm install
```

---

## Development Workflow

### Branch Naming

| Prefix | Use Case | Example |
|--------|----------|---------|
| `feature/` | New features | `feature/multi-language-support` |
| `fix/` | Bug fixes | `fix/trust-score-calculation` |
| `docs/` | Documentation | `docs/api-reference-update` |
| `refactor/` | Code refactoring | `refactor/security-middleware` |
| `test/` | Adding tests | `test/quiz-api-endpoint` |
| `chore/` | Maintenance | `chore/update-dependencies` |

### Commit Messages

Use **Conventional Commits** format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Examples:**
```bash
feat(quiz): add multilingual support for Hindi
fix(trust): correct FLI calculation for edge cases
docs(api): update endpoint documentation
test(profile): add unit tests for user profiling
```

**Types:**
- `feat` — New feature
- `fix` — Bug fix
- `docs` — Documentation
- `style` — Formatting (no code change)
- `refactor` — Code restructuring
- `test` — Adding tests
- `chore` — Maintenance tasks

---

## Code Standards

### JavaScript/Node.js

```javascript
// Use ES6+ features
const calculateScore = (data) => {
  const { fli, dci, tri } = data;
  return (fli * 0.35) + (dci * 0.35) + (tri * 0.30);
};

// Use async/await
async function fetchTrustScore(sessionId) {
  try {
    const result = await db.query('SELECT * FROM trust_scores WHERE session_id = $1', [sessionId]);
    return result.rows[0];
  } catch (error) {
    logger.error('Failed to fetch trust score', { sessionId, error });
    throw error;
  }
}
```

### Python

```python
# Follow PEP 8
def calculate_fli(answers: dict) -> float:
    """Calculate Financial Literacy Index from quiz answers."""
    weights = {
        'interest_rate': 0.30,
        'pin_security': 0.25,
        'savings_knowledge': 0.25,
        'digital_safety': 0.20
    }
    score = sum(answers.get(k, 0) * v for k, v in weights.items())
    return min(max(score, 0.0), 1.0)  # Clamp to [0, 1]
```

### CSS

```css
/* Use CSS custom properties */
:root {
  --color-primary: #6366f1;
  --color-secondary: #8b5cf6;
  --glass-bg: rgba(255, 255, 255, 0.1);
}

/* Use BEM naming */
.card { }
.card__header { }
.card__body { }
.card--highlighted { }
```

### General Rules

- **No comments** unless absolutely necessary for clarity
- **Descriptive variable names** — `billPaymentConsistency` not `bpc`
- **Error handling** — Always handle errors gracefully
- **Security first** — Never log secrets, always validate inputs

---

## Testing

### Run Tests

```bash
# All tests
npm test

# Specific test file
npm test -- --grep "trust score"

# Coverage report
npm run test:coverage
```

### Writing Tests

```javascript
// tests/trust-score.test.js
describe('Trust Score Calculation', () => {
  it('should calculate CTS correctly', () => {
    const input = { fli: 0.8, dci: 0.9, tri: 0.7 };
    const expected = (0.8 * 0.35) + (0.9 * 0.35) + (0.7 * 0.30);
    expect(calculateCTS(input)).toBeCloseTo(expected, 2);
  });

  it('should clamp scores to [0, 1]', () => {
    expect(calculateCTS({ fli: 1.5, dci: 0.5, tri: 0.5 })).toBeLessThanOrEqual(1);
    expect(calculateCTS({ fli: -0.5, dci: 0.5, tri: 0.5 })).toBeGreaterThanOrEqual(0);
  });
});
```

### Test Coverage

Aim for:
- **80%+** overall coverage
- **90%+** for security-critical code
- **100%** for trust score calculations

---

## Pull Request Process

### 1. Before Submitting

- [ ] Code follows style guidelines
- [ ] Tests pass (`npm test`)
- [ ] Linting passes (`npm run lint`)
- [ ] No console.log statements
- [ ] No hardcoded secrets
- [ ] Documentation updated (if applicable)

### 2. Create Pull Request

```bash
# Push your branch
git push origin feature/your-feature-name
```

Then create a PR on GitHub with:

- **Title:** Clear, concise description
- **Description:** What changed and why
- **Linked Issues:** Reference related issues

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes
```

### 3. Review Process

1. **Automated checks** must pass (CI/CD)
2. **At least 1 review** required
3. **Address feedback** promptly
4. **Squash and merge** after approval

---

## Issue Guidelines

### Bug Reports

Use the [bug report template](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/blob/main/.github/ISSUE_TEMPLATE/bug_report.md):

```markdown
**Describe the bug**
Clear description of the issue

**To Reproduce**
Steps to reproduce:
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What should happen

**Screenshots**
If applicable

**Environment**
- OS: [e.g., Windows 11]
- Browser: [e.g., Chrome 120]
- Node.js version: [e.g., 18.17.0]
```

### Feature Requests

```markdown
**Is your feature request related to a problem?**
Clear description of the problem

**Describe the solution you'd like**
What you want to happen

**Describe alternatives you've considered**
Other solutions explored

**Additional context**
Mockups, examples, etc.
```

---

## Project Structure

```
ARTHASETU-2.0/
├── APP/                    # Main application
│   ├── index.html         # Frontend
│   ├── style.css          # Styles
│   ├── script.js          # Client logic
│   └── server/            # Backend
│       ├── index.js       # Express server
│       ├── routes/        # API endpoints
│       ├── middleware/     # Security layers
│       ├── crypto/        # PQC/ZKP/FHE
│       ├── db/            # Database
│       └── utils/         # Helpers
├── FINTECH API DESIGN/    # API docs
├── INDEX CONSTRUCION/     # Trust indices
├── ONBOARDING SCORE/      # Difficulty scoring
├── HYPOTHESIS TESTINGS/   # Statistical tests
├── TRUST SCORE ANALYSIS/  # ML pipeline
├── TRUST ONBOARDING ANALYSIS/  # Barrier analysis
└── Exploratory Data Analysis/  # EDA
```

---

## Community

- **Discussions:** [GitHub Discussions](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/discussions)
- **Issues:** [GitHub Issues](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/issues)
- **Security:** [Security Policy](https://github.com/Apumukherjee819/Underbanked-and-Financial-Inclusion---ARTHASETU-2.0-/blob/main/SECURITY.md)

---

## Recognition

Contributors will be recognized in:
- The project README
- Release notes
- Annual contributor highlights

---

## Questions?

Feel free to open an issue or reach out to the maintainers. We're happy to help!

---

*Thank you for contributing to ARTHASETU 2.0! 🙏*
