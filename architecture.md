# 🛠 Architecture & Principles

`footprint` is designed with strict compliance to **OJP (One Job Program)**, **SOC (Separation of Concerns)**, **DRY (Don't Repeat Yourself)**, and **SST (Single Source of Truth)**.

---

## 📐 Data Flow Diagram

```mermaid
graph TD
    A[CLI Entrypoint / main] --> B[config::load_or_create]
    B --> C[(Profile Configuration)]
    A --> D[audit::Orchestrator]
    D --> D1[Exposure Audit Modules]
    A --> E[remediation::TemplateManager]
    E --> F[template::render]
    F --> G[stdout / Draft Output]
```

---

## 📦 Modular Separation of Concerns (SOC)

*   **`footprint-core` crate:** Manages target identity schema representation (`profile`), input data cleaning and normalization (`sanitizer`), filesystem utilities, configuration setups, and shared error definitions.
*   **`footprint-scanner` crate:** Enforces the `ExposureScanner` trait contract, manages concurrent tokio tasks, and coordinates exposure audit handlers.
*   **`footprint-remediation` crate:** Coordinates opt-out formatting templates and handles legal request rendering.
*   **`footprint-report` crate:** Decouples reporting generators to output structured CSV, JSON, and JSONL formats.
*   **`footprint-logging` crate:** Encapsulates levels and asynchronous progress spinners for real-time console statuses.
*   **`footprint-storage` crate:** Abstracts database storage via the `AuditRepository` trait, implementing a portable `SQLite` client.
*   **`footprint-legal` crate:** Houses modular follow-up templates (non-compliance warnings, cease-and-desists) and regulatory filing structures (GDPR DPAs and CCPA CPPA).
*   **`footprint-cli` crate:** Orchestrates binary target execution, CLI arguments, and setup wizards.

---

## 🗄️ Decoupled Database Migrations (SST & OJP)

To prevent runtime table column errors and support clean updates, Footprint utilizes a version-tracked database schema migration engine:
*   **Single Source of Truth (SST)**: Database tables are initialized and upgraded using a centralized `MIGRATIONS` array defining sequential version-tracked SQL steps.
*   **One Job Program (OJP)**: The migration engine is fully decoupled from the C2 data structures and checks for applied versions via a `schema_version` table.
*   **Transaction Integrity**: All migrations execute within isolated SQLite transaction blocks. If any migration fails, the engine automatically rolls back changes to prevent database corruption.

---

## 🔒 Enterprise Hardened Standards

*   **Memory-Safe Compilation:** Compiled natively to machine code for maximum security and execution speed.
*   **Zero-Unsafe Code:** Checked and enforced at compilation via `#![deny(unsafe_code)]` lints.
*   **API Coverage:** Checked and enforced at compilation via `#![deny(missing_docs)]` lints to ensure 100% documentation completeness.
*   **Code Idioms:** Maintained by resolving all pedantic Clippy rules (`#![warn(clippy::pedantic)]`).
