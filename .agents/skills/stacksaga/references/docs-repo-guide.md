# Working in `stacksaga-docs` Repository

This repository uses **Antora** (AsciiDoc) to publish the StackSaga documentation.

## Repository Layout & Language Scope

- **`docs/`**: Primary **English** documentation (`docs/antora.yml`).
- **`docs-zh/`**: Chinese translation — **do not read or modify `docs-zh/` unless explicitly asked**.
- **`resources/`**: Source `.drawio` diagrams and SVG helpers.
- **`memory/`**: Authoring notes (including `quick-example-doc-style.md`).

### Antora Modules (`docs/modules/`)

| Module | Nav File(s) | Scope |
| :--- | :--- | :--- |
| `foundations` | `nav.adoc` | Microservices basics, CAP theorem, Saga pattern, Atomic transactions & Idempotency, LRT failure analysis |
| `ROOT` | `nav.adoc`, `nav-operations.adoc` | Intro to StackSaga, 3-Stage Architecture, Modulith-to-Microservices, STP/HITL LRT Models, USIP & USNP Catalog, `SagaRegionResolver`, Observability & Metrics |
| `sec` | `nav.adoc` | SEC Overview, Domain Entity & Event Sourcing, Executor Architecture, `SagaTemplate` & Listeners, CHES & D, Starter Properties |
| `stacksaga-database-support` | `nav.adoc` | Event Store overview, MySQL, PostgreSQL, Oracle (coming soon), SQL Partition Support, SQL High-Throughput Guide, Cassandra, ScyllaDB |
| `retry-ring-coordinator` | `nav.adoc` | Retry Architecture, Ring Coordinator (Master/Slave), Connector, Disabled vs. Terminated Transactions |
| `trace-window` | `nav.adoc` | TraceWindow Dashboard & Connector Overview (Servlet/WebFlux) |
| `demo` | `nav.adoc` | Hands-on Quick Examples (e.g., `mysql/stacksaga-mysql-quick-example.adoc`) |

## AsciiDoc & Authoring Conventions

- **Attributes in `docs/antora.yml`**: `{latest-version}` (`1.0-beta`), `{stacksaga-version}` (`1.0.0-SNAPSHOT`), `start_page: foundations:introduction-to-saga-design-pattern.adoc`.
- **Cross-references (`xref:`)**: Use module-qualified targets across modules, e.g. `xref:sec:orchestrator/executor_architecture.adoc#command-executors[Command Executors]` or `xref:ROOT:unified-saga-patterns.adoc#usip-pattern-3-two-stage-lazy-dispatch[...]`.
- **Page metadata**: Include `:description:`, `:keywords:`, and `:page-priority:` where appropriate.
- **Quick-example tutorial standards** (from `memory/quick-example-doc-style.md`):
  - Verify `= Title` matches nav (`nav.adoc` uses empty `xref:...[]` link text, so page title becomes nav label).
  - Include Overview table (Step -> Type Query/Command -> Execution Style -> Compensation), Stage-1 TOC (`xref:#anchor[]`), runnable `curl` commands, and labeled outcomes ("Happy path" / "Compensation path").
  - Verify all code snippets against current SEC APIs (`SagaTemplate`, `ProcessStepManager`, `RevertStepManager`, `stepManager.getResumeKey()`, `.asAsync().invoker(resumeKey -> ..., Duration, Exception.class)`).
