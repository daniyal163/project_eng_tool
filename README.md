# 🎓 CampusPay — Practical TDD Relay Lab (CM3)

Welcome to the **CampusPay** engineering lab for **Engineering Tools (EPITA)**!  
In this lab, our team of 3 engineers builds and tests a student digital wallet and payment service using strict **Test-Driven Development (TDD)** and **PyTest**.

---

## 👥 Team Members

| Role      | Full Name       | EPITA Email              | Writes tests (RED) | Implements (GREEN) |
|-----------|-----------------|--------------------------|--------------------|--------------------|
| Student A | Talal Muzaffar  | talal.muzaffar@epita.fr  | Cycle 1            | Cycle 3            |
| Student B | Daniyal Hussain | daniyal.hussain@epita.fr | Cycle 2            | Cycle 1            |
| Student C | Mackenzie Wood  | mackenzie.wood@epita.fr  | Cycle 3            | Cycle 2            |

---

## 🚀 Quickstart: Local Environment Setup

We use [`uv`](https://docs.astral.sh/uv/) for lightning-fast Python dependency management.

```bash
# 1. Install dependencies into virtualenv
uv sync --extra dev

# 2. Run test suite
uv run pytest

# 3. Run coverage report with branch analysis
uv run pytest --cov=src --cov-branch --cov-report=term-missing
```

---

## 🔁 The TDD Relay Workflow

Our team works in a strict **Red-Green-Refactor Ping-Pong Relay**:

```text
+-----------------------------------------------------------------------------------------+
|  [Cycle 1 : Models & Parametrize]                                                       |
|    • Student A writes tests in tests/test_wallet.py (RED)                               |
|    • Student B implements logic in src/campuspay/wallet.py (GREEN)                      |
|                                                                                         |
|  [Cycle 2 : In-Memory Store & Fixtures]                                                 |
|    • Student B writes tests in tests/test_repository.py & conftest.py (RED)             |
|    • Student C implements store in src/campuspay/repository.py (GREEN)                  |
|                                                                                         |
|  [Cycle 3 : Mocking & Services]                                                         |
|    • Student C writes tests in tests/test_service.py using monkeypatch (RED)            |
|    • Student A implements service in src/campuspay/service.py (GREEN)                   |
|                                                                                         |
|  [Cycle 4 : Coverage & Quality Gate]                                                    |
|    • All three engineers run: uv run pytest --cov=src --cov-branch                      |
|    • Target: Reach >= 85% branch coverage!                                              |
+-----------------------------------------------------------------------------------------+
```

---

## 📝 Commit Conventions

Every stage must be evidenced in the Git commit history:

```bash
# Talal, Student A (RED)
git commit -m "test(cycle1): add tests for wallet validation and parametrized discounts"

# Daniyal, Student B (GREEN)
git commit -m "feat(cycle1): implement wallet validation and discount calculation"

# Daniyal, Student B (RED)
git commit -m "test(cycle2): add repo fixtures and atomic transfer tests"

# Mackenzie, Student C (GREEN)
git commit -m "feat(cycle2): implement WalletRepository in-memory store and transfer"

# Mackenzie, Student C (RED)
git commit -m "test(cycle3): add mocked notification and payment integration tests"

# Talal, Student A (GREEN)
git commit -m "feat(cycle3): implement resilient PaymentService"

# All together
git commit -m "chore(cycle4): reach 90% branch coverage"
```

---