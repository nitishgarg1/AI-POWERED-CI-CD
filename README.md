# 🚀 AI-Powered CI/CD Pipeline

> A DevSecOps pipeline built on GitHub Actions that tests, scans and analyzes a FastAPI application on every run, then publishes a live engineering dashboard with AI-generated insights from Google Gemini.

![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?logo=github&logoColor=white)
![Coverage Gate](https://img.shields.io/badge/Coverage%20Gate-80%25-brightgreen)

**🌐 Live Dashboard:** [nitishgarg1.github.io/AI-POWERED-CI-CD](https://nitishgarg1.github.io/AI-POWERED-CI-CD/)

---

## 📖 Overview

Most CI/CD pipelines only tell you whether a build passed or failed. This project also explains **what the results mean**.

On every run, the pipeline:

1. Runs the test suite and enforces a minimum code-coverage gate
2. Checks code style with Flake8
3. Scans the application code for security issues with Bandit
4. Audits dependencies for known vulnerabilities with pip-audit
5. Sends the combined results to **Google Gemini**, which writes a plain-language health summary with recommendations
6. Publishes everything to a single **AI DevOps Dashboard** on GitHub Pages

## ✨ Features

- ✅ **Automated testing** with `pytest` and an enforced **80% coverage gate**
- 🧹 **Static code analysis** with Flake8 (HTML report)
- 🔐 **Security scanning (SAST)** with Bandit
- 📦 **Dependency scanning (SCA)** with pip-audit
- 🤖 **AI-generated insights** from Google Gemini, with retry and multi-model fallback
- 📊 **Live dashboard** showing risk score, deployment readiness, test results, coverage and links to every detailed report
- 🔗 **Shared `status.json`** passed between jobs as the single source of truth
- 🛡️ **Resilient design:** scanners record warnings without blocking report delivery, and an AI outage never stops the dashboard from publishing

## 🏗️ Pipeline Architecture

```mermaid
flowchart LR
    A([Manual Trigger<br/>workflow_dispatch]) --> B[1. Test<br/>pytest + coverage]
    B --> C[2. Lint<br/>Flake8]
    C --> D[3. Security<br/>Bandit]
    D --> E[4. Dependency Scan<br/>pip-audit]
    E --> F[5. AI Analysis<br/>Google Gemini]
    F --> G[6. Deploy Report<br/>GitHub Pages]
    G --> H([Live Dashboard])
```

| Stage | Job | Tool | What it does |
|-------|-----|------|--------------|
| 1 | `test` | pytest, pytest-cov, pytest-html | Runs tests and fails the build if coverage is below 80% |
| 2 | `lint` | Flake8 | Checks code style and generates an HTML report |
| 3 | `security` | Bandit | Scans `app/` for common security issues |
| 4 | `dependency-scan` | pip-audit | Audits `requirements.txt` for known CVEs and builds an HTML report |
| 5 | `ai-analysis` | Gemini API | Analyzes the combined results and writes an AI summary |
| 6 | `deploy-report` | GitHub Pages (`deploy-pages`) | Packages all reports and publishes the dashboard |

Each job updates a shared `status.json` and passes it to the next job as an artifact:

```json
{
  "tests": "passed",
  "coverage": 80.36,
  "lint": "warning",
  "security": "warning",
  "dependency": "passed"
}
```

> A scanner reports `warning` when it finds issues. Findings are surfaced on every run without blocking the dashboard from publishing. Only failing tests or coverage below 80% stop the pipeline.

### How the dashboard decides risk

| Condition | Risk | Deployment status |
|-----------|------|-------------------|
| All checks passed | LOW | SAFE TO DEPLOY ✅ |
| Lint, security or dependency has a warning | MEDIUM | NOT SAFE ❌ |
| Tests did not pass | HIGH | NOT SAFE ❌ |

## 🧩 The Application

The pipeline runs against a small FastAPI service with JWT authentication and an in-memory users API.

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/v1/auth/login` | Returns a JWT access token | No |
| POST | `/api/v1/users/` | Create a user | Yes |
| GET | `/api/v1/users/` | List users | Yes |
| GET | `/api/v1/users/{id}` | Get a user | Yes |
| DELETE | `/api/v1/users/{id}` | Delete a user | Yes |
| GET | `/health` | Health check | No |

Interactive API docs are served at `/docs`, and the app serves a small login and users UI at `/`.

> **Note:** the login uses a hardcoded demo account and an in-memory database. It exists to give the pipeline something realistic to test and scan. It is not intended for real use.

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| CI/CD | GitHub Actions, GitHub Pages |
| Language and framework | Python 3.11, FastAPI, Uvicorn |
| Auth | python-jose (JWT) |
| Testing | pytest, pytest-cov, pytest-html |
| Code quality | Flake8, flake8-html |
| Security | Bandit (SAST), pip-audit (SCA) |
| AI | Google Gemini API |
| Containers | Docker |
| Tooling | YAML, jq, curl |

## 📁 Project Structure

```
.
├── .github/
│   └── workflows/
│       └── ai.yaml            # AI CI/CD pipeline definition
├── app/
│   ├── api/v1/                # auth and users routes
│   ├── core/                  # config, security, dependencies
│   ├── db/                    # in-memory database
│   ├── models/                # data models
│   ├── schemas/               # request and response schemas
│   ├── services/              # business logic
│   ├── templates/index.html   # app UI
│   └── main.py                # FastAPI entry point
├── tests/                     # pytest test suite
├── reports/
│   └── index.html             # AI DevOps Dashboard (source)
├── Dockerfile
├── requirements.txt
└── README.md
```

## ⚙️ Getting Started

### Run the app locally

```bash
git clone https://github.com/nitishgarg1/AI-POWERED-CI-CD.git
cd AI-POWERED-CI-CD

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

uvicorn app.main:app --reload
```

Then open:

- App UI: http://127.0.0.1:8000
- API docs: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

Run the command from the project root, not from inside `app/`.

### Run with Docker

```bash
docker build -t fastapi-app .
docker run -p 8000:8000 fastapi-app
```

## 🧪 Run the Checks Locally

```bash
pip install pytest pytest-cov pytest-html flake8 bandit pip-audit

# Tests with the coverage gate
PYTHONPATH=. pytest --cov=app --cov-report=term-missing --cov-fail-under=80

# Lint
flake8 . --max-line-length=120

# Security scan
bandit -r app/

# Dependency audit
pip-audit -r requirements.txt
```

## 🚀 Set Up the Pipeline on Your Own Repository

### 1. Add the Gemini API key

Get a free key from [Google AI Studio](https://aistudio.google.com/apikey), then go to **Settings → Secrets and variables → Actions → New repository secret** and add:

| Name | Value |
|------|-------|
| `GEMINI_API_KEY` | Your Gemini API key |

### 2. Run the pipeline

1. Open the **Actions** tab
2. Select **AI CI/CD Pipeline**
3. Click **Run workflow**

### 3. Enable GitHub Pages

Go to **Settings → Pages** and set:

- **Source:** GitHub Actions

Do this before the first run. The `deploy-report` job then publishes the dashboard directly, with no `gh-pages` branch needed.

Your dashboard will be available at:

```
https://<your-username>.github.io/<repository-name>/
```

## 📊 Published Reports

| Report | Path |
|--------|------|
| Dashboard (home) | `/` |
| Test report | `/test-report/report.html` |
| Coverage report | `/test-report/htmlcov/index.html` |
| Lint report | `/lint-report/flake8-report/index.html` |
| Security report | `/security-report/bandit-report.html` |
| Dependency report | `/dependency-report/dependency-report.html` |
| AI insights | `/ai-report/ai-report.txt` |
| Raw status data | `/status.json` |

## 🔧 Configuration

| What | Where | Notes |
|------|-------|-------|
| Coverage threshold | `--cov-fail-under=80` in the `test` job | Raise or lower to match your standards |
| Lint line length | `--max-line-length=120` in the `lint` job | Adjust to your style guide |
| Gemini models | `MODELS` variable in the `ai-analysis` job | Tried in order, with retries on 429 and 5xx errors. Update when Google retires a model |
| AI step blocking | `continue-on-error: true` on `ai-analysis` | Remove it to make the whole pipeline fail when the AI step fails |

## 👨‍💻 Author

**Nitish Garg**

[![GitHub](https://img.shields.io/badge/GitHub-nitishgarg1-181717?logo=github&logoColor=white)](https://github.com/nitishgarg1)

---

⭐ If you found this project useful, consider giving it a star!
