# FastAPI End-to-End

<div align="center">

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Learning-009688?logo=fastapi&logoColor=white)
![Package Manager](https://img.shields.io/badge/Package%20Manager-uv-DE5FE9)
![License](https://img.shields.io/badge/License-MIT-green)

**A hands-on journey from FastAPI fundamentals to production-ready REST APIs.**

[Learning Goals](#-learning-goals) · [Getting Started](#-getting-started) · [Milestones](#-learning-milestones) · [License](#-license)

</div>

---

## About the Project

This repository tracks versioned progress through end-to-end API engineering with FastAPI.

It starts with routing and request/response validation, then grows toward layered architecture, database persistence, authentication, authorization, error handling, testing, and deployment.

---

## 🎯 Learning Goals

| Area | What you will practice |
| --- | --- |
| **HTTP APIs** | Routing, request validation, response models, and status codes |
| **Architecture** | Pydantic schemas, database models, services, and clear API boundaries |
| **Dependency Injection** | Reusable dependencies and testable application components |
| **Persistence** | SQLAlchemy models and Alembic database migrations |
| **Security** | Authentication, authorization, and secure configuration |
| **Reliability** | Consistent errors, API versioning, and OpenAPI documentation |
| **Quality** | pytest and HTTPX testing |
| **Delivery** | Git milestones and semantic version tags |

---

## 🛠️ Technology

| Category | Tools |
| --- | --- |
| Language | Python 3.12 |
| API | FastAPI, Pydantic, Uvicorn |
| Database | SQLAlchemy, Alembic |
| Testing | pytest, HTTPX |
| Environment | uv, VS Code, WSL2 |
| Version Control | Git, GitHub |

---

## 📦 Current State

The repository currently contains the initial Python package structure and a command-line entry point.

```text
src/
└── fastapi_end_to_end/
    └── __init__.py
```

The entry point is registered as `fastapi-end-to-end`:

```bash
uv run fastapi-end-to-end
```

Start the FastAPI development server with:

```bash
uv run fastapi dev
```

The server runs at <http://127.0.0.1:8000>. Interactive API documentation is available at <http://127.0.0.1:8000/docs>.

<details>
<summary>Expected output</summary>

```text
Hello from fastapi-end-to-end!
```

</details>

---

## 🚀 Getting Started

### Prerequisites

- Python 3.12
- [uv](https://docs.astral.sh/uv/) package manager
- Git

### Setup

```bash
# Clone the repository
git clone https://github.com/dev-rajeshsinha/fastapi-end-to-end.git

# Enter the project
cd fastapi-end-to-end

# Create the environment and install the project
uv sync

# Run the current entry point
uv run fastapi-end-to-end
```

---

## 🗺️ Learning Milestones

> Each milestone should be implemented, verified, committed, and tagged with an appropriate semantic version.

- [ ] **Milestone 1 — Core API**
  - Routing
  - Request and response validation
- [ ] **Milestone 2 — Structured Schemas**
  - Pydantic models
  - Clear API contracts
- [ ] **Milestone 3 — Layered Architecture**
  - Routers, services, and dependency injection
- [ ] **Milestone 4 — Database**
  - SQLAlchemy models
  - Alembic migrations
- [ ] **Milestone 5 — Security**
  - Authentication
  - Authorization
- [ ] **Milestone 6 — API Quality**
  - Consistent error handling
  - API versioning
  - OpenAPI documentation
- [ ] **Milestone 7 — Testing**
  - Unit tests
  - API integration tests
- [ ] **Milestone 8 — Production**
  - Secure configuration
  - Deployment readiness

---

## 🧪 Testing

Testing tools are planned for later milestones. The project will use:

- **pytest** for unit and application testing
- **HTTPX** for FastAPI API integration testing

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

<div align="center">

**Build it. Test it. Ship it.**

</div>
