# Junior – Le Terrible | Project Documentation
Documentation about the project based on UML, MCD, MLD, MPD

![Documentation](https://img.shields.io/badge/Documentation-Technical-blue)
![Methodology](https://img.shields.io/badge/Methodology-Unified_Process-6A5ACD)
![Modeling](https://img.shields.io/badge/Modeling-UML-orange)
![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Development-orange)

## 📖 Overview

**Junior – Le Terrible** is an e-commerce system dedicated to selling manga volumes and merchandise.

This repository, **`jlt-manga-ecommerce-docs`**, centralizes the functional, technical, and architectural documentation shared by the web application, Android application, and backend API.

It serves as the **single reference point** for project requirements, business rules, UML diagrams, database design, architecture decisions, testing documentation, and project deliverables.

> **Scope:** This repository contains documentation and database design artifacts, not the production source code of the web, Android, or API applications.

---

## 🎯 Objectives

- Maintain consistent requirements across all applications.
- Document business rules and acceptance criteria.
- Model the system using UML and the Unified Process.
- Keep the conceptual, logical, and physical data models aligned.
- Record architectural decisions and API contracts.
- Make project documentation easy to review and maintain.
- Support academic reporting and project handover.

---

## 🏗️ System Architecture

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| Web application | ASP.NET Core MVC | Customer interface and web administration |
| Android application | Kotlin, Jetpack Compose | Mobile customer interface |
| Backend API | ASP.NET Core Web API | Shared business logic and data access |
| Database | PostgreSQL | Persistent storage |
| Payment provider | Stripe | Payment processing |

```text
          +------------------------+
          |    Web Application     |
          | Customer + Admin Area  |
          +-----------+------------+
                      |
                      v
              +---------------+
              | ASP.NET Core  |
              |   REST API    |<-------- Android Application
              +-------+-------+
                      |
              +-------+-------+
              |               |
              v               v
          PostgreSQL        Stripe
```

**Architectural principles**

- Both clients use the same REST API.
- The web administration area is part of the web application, not a separate application.
- Neither client connects directly to PostgreSQL.
- The backend enforces business rules and access control.
- Stripe webhooks are verified and processed idempotently by the backend.

---

## 📁 Documentation Structure

The following is the **proposed target structure**. Directories and files should be created as documentation is produced.

```text
jlt-manga-ecommerce-docs/
│
├── 01-project-management/
│   ├── project-charter.md
│   ├── scope.md
│   ├── stakeholders.md
│   ├── glossary.md
│   └── roadmap.md
│
├── 02-requirements/
│   ├── functional-requirements.md
│   ├── non-functional-requirements.md
│   ├── business-rules.md
│   ├── use-case-catalog.md
│   └── acceptance-criteria.md
│
├── 03-analysis-and-design/
│   ├── use-case-diagrams/
│   ├── activity-diagrams/
│   ├── sequence-diagrams/
│   ├── class-diagrams/
│   └── architecture/
│       ├── component-diagram.md
│       ├── deployment-diagram.md
│       └── decisions/
│
├── 04-database/
│   ├── conceptual-model/
│   ├── logical-model/
│   ├── physical-model/
│   ├── schema/
│   │   ├── 001-types.sql
│   │   ├── 002-tables.sql
│   │   ├── 003-constraints-indexes.sql
│   │   ├── 004-functions-triggers.sql
│   │   └── 005-reference-data.sql
│   └── data-dictionary.md
│
├── 05-api/
│   ├── openapi.yaml
│   ├── authentication.md
│   ├── authorization.md
│   ├── errors.md
│   └── stripe-webhooks.md
│
├── 06-testing/
│   ├── test-strategy.md
│   ├── test-cases.md
│   └── traceability-matrix.md
│
├── 07-deployment/
│   ├── environments.md
│   ├── configuration.md
│   ├── security.md
│   └── backup-and-recovery.md
│
├── 08-reports/
│   └── project-report/
│
├── assets/
│   └── diagrams/
│
├── CHANGELOG.md
└── README.md
```

### Directory Responsibilities

| Directory | Purpose |
|-----------|---------|
| `01-project-management` | Scope, stakeholders, terminology, and planning |
| `02-requirements` | Requirements, use cases, and business rules |
| `03-analysis-and-design` | UML models, architecture, and design decisions |
| `04-database` | MCD, MLD, MPD, SQL schema, and data dictionary |
| `05-api` | API contract, security, and Stripe integration |
| `06-testing` | Test plans, test cases, and requirement traceability |
| `07-deployment` | Environments, deployment, and operational security |
| `08-reports` | Academic reports and project deliverables |
| `assets` | Images and exported diagrams |

---

## 🔄 Development Methodology

The project follows the **Unified Process**, organized into four phases:

1. **Inception:** define the scope, stakeholders, primary use cases, and feasibility.
2. **Elaboration:** refine requirements, establish architecture, model the domain, and address major risks.
3. **Construction:** implement and test the API, web application, and Android application iteratively.
4. **Transition:** validate, deploy, document, and deliver the system.

Artifacts should be updated throughout iterations rather than treated as one-time documents.

---

## 🧩 Domain Model

The current domain design includes:

- **Products:** an abstract `Product` concept specialized into `Tome` and `Goodie`.
- **Manga catalogue:** `Manga → Edition → Tome`.
- **Authors:** one author associated with each manga under the current business model.
- **Genres:** a manga can belong to multiple genres, through `classification`.
- **Customers:** accounts and addresses, with `Address` treated as a value type in the conceptual model.
- **Commerce:** carts, orders, order items, payments, and deliveries.
- **Payments:** Stripe is the sole payment provider.

### Key Business Rules

| ID | Rule |
|----|------|
| BR-001 | A product is a manga volume or a goodie. |
| BR-002 | A manga may have multiple editions; each edition may contain multiple volumes. |
| BR-003 | A manga may have multiple genres. |
| BR-004 | Each order has at most one payment record under the current model. |
| BR-005 | Each order has one associated delivery under the current model. |
| BR-006 | Payment success is established from trusted Stripe information, not a browser callback alone. |
| BR-007 | A recorded shipping date cannot be in the future; it may be null. |
| BR-008 | Administrative operations require an authorized administrator. |

> Business rules and database constraints must be kept synchronized. Decisions about retries, refunds, order cancellation, and product specialization should be recorded explicitly as the design is finalized.

---

## 🗄️ Database Documentation

The database uses **PostgreSQL**. Documentation should include:

- **MCD:** conceptual entities, associations, and cardinalities.
- **MLD:** relational tables, primary keys, foreign keys, and normalization.
- **MPD:** PostgreSQL-specific types, constraints, indexes, functions, and triggers.
- **Data dictionary:** column definitions, nullability, uniqueness, and business meaning.
- **Reference data:** countries, genres, and other controlled vocabularies.

### SQL File Conventions

- Use lowercase `snake_case` for tables and columns.
- Prefer explicit constraint names such as `pk_product`, `fk_edition_manga`, and `uq_payment_order`.
- Store schema changes in versioned migration files for real deployments; the numbered SQL files above are documentation/reference scripts, not a substitute for migrations.
- Never commit production credentials or customer data.

### Trigger Documentation

For each trigger, document:

1. Trigger name and table.
2. Event (`INSERT`, `UPDATE`, or `DELETE`) and timing.
3. Business rule enforced.
4. Associated PL/pgSQL function.
5. Test cases, including rejected operations.

Examples considered for this project include product modification timestamps and payment status transition validation.

---

## 🔌 API Documentation

The REST API contract should be documented using **OpenAPI**.

Recommended content:

- Resource endpoints and HTTP methods.
- Request and response schemas.
- Authentication and role-based authorization.
- Validation errors and HTTP status codes.
- Pagination, sorting, and filtering conventions.
- Stripe payment and webhook flows.
- Idempotency and error recovery rules.

> `05-api/openapi.yaml` is a planned contract file. Its contents should reflect implemented API behavior and be versioned alongside backend changes.

---

## 🧪 Testing and Traceability

Maintain a traceability matrix connecting:

`Requirement → Use Case → Design Element → Test Case`

Recommended test categories:

- Unit tests for business rules.
- API integration tests against a test PostgreSQL database.
- Authorization tests for customer and admin endpoints.
- Database constraint and trigger tests.
- End-to-end web and Android scenarios.
- Stripe test-mode and duplicate-webhook scenarios.

---

## 📝 Documentation Conventions

- **Language:** English for repository documentation and technical identifiers.
- **Format:** Markdown for prose, PlantUML or Mermaid for source-controlled diagrams, and SQL for database definitions.
- **Naming:** lowercase, hyphen-separated Markdown filenames; `snake_case` for PostgreSQL identifiers.
- **Diagrams:** keep editable source files together with any exported PNG/SVG images.
- **Changes:** update affected requirements, diagrams, and tests in the same pull request when possible.
- **Decisions:** record significant architecture choices in `03-analysis-and-design/architecture/decisions/`.

---

## 🤝 Contribution Workflow

1. Create a feature or documentation branch.
2. Update the relevant documents and diagrams.
3. Check terminology, links, and cross-document consistency.
4. Submit a pull request with a short explanation of the changes.
5. Review and merge after validation.

Example branch names:

- `docs/database-ml-d`
- `docs/use-case-diagrams`
- `docs/stripe-payment-rules`

---

## 🚀 Getting Started

Clone the documentation repository:

```bash
git clone https://github.com/Millet-Lab/jlt-manga-ecommerce-docs.git
cd jlt-manga-ecommerce-docs
```

> The GitHub URL assumes the repository is hosted under `Millet-Lab`. Replace it if your actual repository location differs.

Read this README first, then consult `02-requirements/business-rules.md`, `03-analysis-and-design/`, and `04-database/` as those documents become available.

No application runtime is required to read the Markdown documentation. A Markdown viewer and a UML diagram editor are sufficient for most contributions.

---

## 📌 Development Status

**Status: In Development**

The structure and deliverables described here are **planned**; they are not claims that every document already exists.

### Documentation Checklist

- [x] Project scope and stakeholder analysis
- [x] Functional and non-functional requirements
- [x] Use-case catalogue and diagrams
- [x] Business rules catalogue
- [x] Analysis and design class diagrams
- [x] Sequence and activity diagrams
- [x] MCD, MLD, and MPD
- [x] PostgreSQL schema and data dictionary
- [ ] REST API OpenAPI contract
- [ ] Stripe payment workflow and webhook rules
- [ ] Test strategy and traceability matrix
- [ ] Deployment and security documentation
- [ ] Final academic project report

---

## 🔗 Related Repositories

| Repository | Purpose |
|------------|---------|
| `jlt-ecommerce-api` | ASP.NET Core REST API and backend business logic |
| `jlt-client-web` | ASP.NET Core MVC customer website and administration |
| `jlt-client-android` | Kotlin / Jetpack Compose customer application |
| `jlt-manga-ecommerce-docs` | Shared project documentation (this repository) |

---

## 📄 License

No license has been specified yet. Add a `LICENSE` file if you decide to publish the documentation under an open-source license.
