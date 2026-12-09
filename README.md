# URL Shield AI 🛡️

[![CI Pipeline](https://github.com/mdsubhansami/URL-Shield-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/mdsubhansami/URL-Shield-AI/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python: 3.12+](https://img.shields.io/badge/Python-3.12%2B-blue?logo=python)](https://www.python.org/)
[![Node: 22 LTS](https://img.shields.io/badge/Node-22%20LTS-green?logo=node.js)](https://nodejs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi)](https://fastapi.tiangolo.com/)
[![React: 18](https://img.shields.io/badge/React-18-61DAFB?logo=react)](https://react.dev/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Android-4285F4?logo=android)](https://developer.android.com/jetpack/compose)

A real-time, explainable, and privacy-first phishing and suspicious-URL analysis platform. Built with **FastAPI**, **React 18**, **PostgreSQL 16**, **Jetpack Compose (Android)**, and a pure-Python machine learning inference engine.

---

## ⚡ Key Capabilities

- **Explainable Detection Engine:** 20+ heuristics evaluating brand impersonation, IDN homographs, obfuscated IP formats, suspicious extensions, high-entropy tokens, and dynamic DNS providers.
- **Privacy By Design:** Target URLs are **never persisted or logged in raw form**. Ephemeral analysis in memory; persisted data undergoes deterministic redaction (query values `***`, userinfo removed, fragments dropped, tokens `<redacted>`).
- **Zero-Pickle Machine Learning (`urlshield_ml`):** Lightweight logistic regression classifier with pure-Python inference loading weights from verified JSON.
- **Threat Intelligence Adapters:** Optional, consent-gated integration with Google Safe Browsing v4 and VirusTotal v3 (strictly skips private and loopback networks to prevent SSRF).
- **Client Parity:** Full-featured web app (React 18, Tailwind CSS, Vite) and native mobile app (Jetpack Compose, Material 3, share-to-scan intent with confirmation).
- **Hardened Security:** Memory-hard Argon2id password hashing, constant-time verification, cryptographic server-side sessions, double-submit HMAC CSRF defense, and sliding-window rate limiting.

---

## 🏗️ Repository Layout

```
.
├── apps/
│   ├── web/                     # React 18 / TypeScript / Tailwind CSS / Vite
│   └── android/                 # Jetpack Compose / Material 3 / Retrofit / Keystore
├── services/
│   ├── api/                     # FastAPI core / SQLAlchemy 2.x / Alembic / Security
│   └── ml/                      # urlshield_ml package (pure-Python features & inference)
├── docs/                        # Comprehensive architectural & technical specifications
│   ├── architecture.md          # System topology & data flows
│   ├── api.md                   # OpenAPI & endpoint schemas
│   ├── database.md              # Database schemas & retention purge queries
│   ├── detection-engine.md      # Heuristic weights, scoring & verdict rules
│   ├── security.md              # Authentication, CSRF & SSRF mitigations
│   ├── privacy.md               # Deterministic URL redaction specification
│   ├── threat-model.md          # Threat matrix & residual risks
│   ├── deployment.md            # Docker Compose & production guide
│   └── troubleshooting.md       # Diagnostics & error recovery
├── .github/workflows/ci.yml     # Automated multi-tier CI pipeline
├── docker-compose.yml           # Multi-container orchestration (db, api, web)
├── Makefile                     # Developer commands
└── .env.example                 # Environment configuration template
```

---

## 🚀 Quick Start with Docker Compose

Ensure Docker Engine 24+ and Docker Compose v2+ are installed:

```bash
# 1. Clone repository
git clone https://github.com/mdsubhansami/URL-Shield-AI.git
cd URL-Shield-AI

# 2. Configure environment
cp .env.example .env

# 3. Build and launch services
docker compose up --build -d
```

Once running:
- **Web Application:** `http://localhost:3000`
- **Backend API:** `http://localhost:8000`
- **API Documentation:** `http://localhost:8000/docs`
- **Readiness Health Probe:** `http://localhost:8000/api/v1/health/ready`

---

## 🛠️ Local Development & Testing

### 0. One-Click Start Server Bot (Recommended Locally)
Run both the FastAPI backend (`127.0.0.1:8000`) and Vite React frontend (`127.0.0.1:5173`) with automatic health monitoring, unified log streaming, auto-restart watchdog, and clean shutdown:

```bash
# Cross-platform Python bot
python start_server_bot.py

# Windows double-click / cmd launcher
start_server.bat

# Useful options:
python start_server_bot.py --check       # Run pre-flight checks only
python start_server_bot.py --status      # Probe live API & Web health
python start_server_bot.py --no-browser  # Start without opening browser
```

### 1. Backend API & ML Engine
```bash
# Set up Python virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies and editable ML package
pip install -r services/api/requirements.txt
pip install -e services/ml

# Run linter
ruff check services/api services/ml

# Run test suite
pytest services/api services/ml -v
```

### 2. Web Frontend
```bash
cd apps/web

# Install dependencies
npm ci

# Run linter & typecheck
npm run lint
npm run typecheck

# Run unit tests
npm test

# Build production bundle
npm run build
```

### 3. Android Application
```bash
cd apps/android

# Run JVM unit tests (requires JDK 17 & Android SDK)
./gradlew test
```

---

## 📊 Verdict Categories

The platform resolves one of four deterministic verdicts:

1. **Malicious Threat (`malicious`):** Confirmed by an external threat intelligence provider, or heuristics accumulate a risk score $\ge 85$ with at least two high-severity findings.
2. **Suspicious (`suspicious`):** Heuristic risk score $\ge 25$.
3. **No Known Threat Found (`no_known_threat_found`):** All checks executed cleanly without finding indicators. When run without external lookups, a `LIMITED_COVERAGE` info finding is attached.
4. **Unknown / Inconclusive (`unknown`):** An external provider was configured and requested but encountered an error/timeout, and heuristics did not reach suspicious.

> [!WARNING]
> **Safety Disclaimer:** URL Shield AI analysis is probabilistic. The absence of detected threats does not guarantee that a target is harmless. Never enter sensitive passwords or banking credentials on unverified websites.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
