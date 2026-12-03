# Global Banking — Layered Python Service Architecture

Modular Python banking backend demonstrating separation of concerns across domain models, repositories, business-rule services, custom domain exceptions, and unit tests.

## Architecture

```text
global-banking/
├── models/         Account entities and domain state representations
├── repositories/   Data-access abstraction layer
├── services/       Core banking logic (AccountManager, AccountPrivilegesManager, TransactionManager)
├── exception/      Typed domain exceptions for invalid state transitions and privilege checks
├── views/          Interactive CLI presentation layer (AccountUI)
├── config/         Privilege limits and service configuration
└── tests/          Automated unit tests (test_account_manager.py)
```

## Running Locally

```bash
python3 main.py
```

## Running Unit Tests

```bash
python3 -m unittest discover -s tests
```
