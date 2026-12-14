---
name: stacksaga
description: >-
  Comprehensive architectural and implementation reference for the StackSaga framework and the stacksaga-docs repository.
  Use this skill when answering questions about StackSaga, designing or writing StackSaga Spring Boot sagas (DomainEntity, Executors, SagaTemplate, USIP/USNP patterns, Event Stores, Ring Coordinator, TraceWindow, Metrics), or editing/refining English documentation under docs/.
---

# StackSaga Framework & Documentation Skill

StackSaga is an **embedded, domain-centric Saga orchestration ecosystem** for Spring Boot (Java 21+, imperative Spring MVC and reactive Spring WebFlux) that solves distributed transaction consistency across microservices and modular monoliths without dedicated orchestration servers or the Transactional Outbox pattern.

---

## 1. Core Architectural Mental Model

| Concept | How StackSaga Works |
| :--- | :--- |
| **Embedded Orchestrator** | Any microservice adds `stacksaga-spring-boot-starter` to run the **Saga Execution Coordinator (`SEC`)** in-process for its own business domain. Downstream participating services remain **zero-dependency utility services** (standard REST, gRPC, GraphQL, or Kafka/RabbitMQ consumers). |
| **Unified Hybrid LRT Engine** | **One single `SEC` engine** natively runs **Continuous (STP)**, **Pausable Wait-States / HITL**, and **Two-Stage Async Broker** steps inside the exact same saga workflow. There is no "sync mode vs. async mode" switch. |
| **Modular Monolith -> Microservices** | Build Day-1 moduliths with isolated schemas and local Spring bean calls inside Executors (`<1ms`), then extract modules to microservices later by swapping only the client call inside the Executor — zero saga/workflow rewrite. |
| **Zero-Infrastructure Event Store** | Uses your orchestrator's existing database (`MySQL`, `PostgreSQL`, `Cassandra`, `ScyllaDB` — `Oracle` coming soon) via `stacksaga-database-support` to persist immutable `DomainEntity` snapshots and step tryout history. |
| **Dual-Flow Compensation** | Non-retryable failures in `doProcess()` engage **Deterministic Reverse Autopilot** (LIFO unwinding of completed `CommandExecutor`s via `doRevert()`, automatically skipping `QueryExecutor`s). Both forward and revert flows support continuous and pausable steps. |
| **No Transactional Outbox Needed** | Rule 1 splits DB writes and broker publishes into separate consecutive Executors. The Event Store + Retry Ring Coordinator replace the `outbox` table and relay process. |
| **3-Stage Deployment Path** | **Stage 1 (Basic)**: Orchestrator + Event Store + utility services. **Stage 2 (Retry-Ready)**: + `stacksaga-ring-coordinator` & `stacksaga-ring-coordinator-connector` (Murmur3 token ring, lock-free). **Stage 3 (Observability)**: + `stacksaga-trace-window-connector-*` & `stacksaga-spring-boot-starter-metrics`. |

### CHES & D Layered Architecture

StackSaga extends Spring's 3-layer architecture into 5 layers:
1. **C — Controller**: REST/GraphQL/Webhook endpoints; delegates to Handler or calls `sagaTemplate.resume(...)`.
2. **H — Handler**: Initializes `DomainEntity`, calls `sagaTemplate.init(...)`, queries `getCurrentState(...)`, optionally implements `TransactionEventListener` for ephemeral UI/log push.
3. **E — Executor**: Atomic saga steps (`CommandExecutor`, `QueryExecutor`, `PreExecutor`, `PostExecutor`) + staged Step Manager navigation + `doRevert()`.
4. **S — Service**: Plain Spring domain services (zero StackSaga awareness).
5. **D — Data Access**: Repositories (JPA/JDBC/R2DBC) and external service clients (REST/gRPC/Kafka).

---

## 2. The 6 Non-Negotiable Invariants

1. **One Executor = One Atomic Transaction**: An executor touches **at most one** external service, message broker, or local database boundary. Never combine a DB write and a remote call/publish in one executor (except an idempotent, saga-private scratch upsert preceding a remote call).
2. **At-Least-Once Execution -> Always Forward `idempotencyKey`**: Every `doProcess()` and `doRevert()` can run more than once (retries, crashes, wait-state timeouts). Always forward `context.idempotencyKey()` (or `context.primaryExecutionIdempotencyKey()` in `doRevert()` to address the forward effect) and treat "already processed" / "not found on revert" as success.
3. **Executor Runs at Most Once per Transaction (No Revisits)**: `toNextExecutor(...)` / `resumeToNextExecutor(...)` must never target an executor that already executed in the same transaction (including itself). Model loops/retries with an alternative card as distinct executor classes.
4. **Immutability Rules**:
   - **Never** mutate `DomainEntity` inside `.asAsync().invoker(...)` / `.reactiveInvoker(...)` (Stage 1 commits before Stage 2 runs).
   - **Never** mutate `finalDomainEntityState()` in `doRevert()`; pass rollback metadata backward via `context.revertHintStore()`.
   - **Never** change `@SagaDomainEntity(name = "...")` or `@SagaExecutor(value = "...")` while historical transactions exist in the Event Store.
   - **Never** change the type of an existing `DomainEntity` property (add a new property instead); nested classes must extend `UnknownPropertyArchive`.
5. **Exception Discipline**:
   - `doProcess()` throws `RetryableExecutorException` (transient infra fault -> Retry Subsystem) or `NonRetryableExecutorException` (permanent business fault -> reverse compensation). Uncaught `RuntimeException`s are wrapped as `NonRetryableExecutorException` with `compensateThisStep(true)`.
   - `doRevert()` (and `PreExecutor`/`PostExecutor`) may **only** throw `RetryableExecutorException`. Throwing any other exception halts compensation immediately as `REVERT_FAILED` (`Terminated Transaction`). Tolerate non-fatal revert issues via `try/catch` + `revertHintStore()`.
6. **Event Naming & Lifecycle Checks**:
   - Step event names must match `^[A-Za-z0-9]+(?:_[A-Za-z0-9]+)*$` (no hyphens, spaces, or `__`).
   - Never use `context.resumeContext().isEmpty()` to detect initial vs. resumed runs (callbacks can have empty bodies); separate pausing and resumed executors or check domain state.
   - Never put critical business logic in `TransactionEventListener` (at-most-once delivery; skipped on crash after commit). Use a `QueryExecutor` instead.

---

## 3. Quick Cheat-Sheet: Core APIs & Patterns

### Choosing Step Integration Pattern (USIP)

| Pattern | Fluent Syntax | When to Use | Key Trade-off |
| :--- | :--- | :--- | :--- |
| **1. Sync-Continuous** | `.success("EVT").asSync().noPause().toNextExecutor(Next.class)` (or `.complete()`) | Fast local DB, REST, gRPC (`< 500ms`), or publish-without-waiting. | Holds thread (blocking) or `Mono` (reactive) during call. Unsafe for long waits. |
| **2. Sync-Paused** | `.success("EVT").asSync().pauseUntilResume(Duration).resumeToNextExecutor(Next.class)` (or `.resumeToComplete()`) | Human approvals (HITL), 3DS redirects, slow webhooks where initial session token must be saved to `DomainEntity`. | Releases 100% of threads while parked (`ExecutionStatus.NOT_YET`). **Unsafe** if callback can arrive faster than DB commit. |
| **3. Async-Paused (Commit Barrier)** | `.success("EVT").asAsync().invoker(resumeKey -> ..., retryDur, Ex.class).pauseUntilResume(Duration).resumeToNextExecutor(Next.class)` | Kafka, RabbitMQ, SQS, or fast HTTP fire-and-forget where callback can arrive in milliseconds. | Commits `PAUSED` state **first** (Stage 1), then runs lambda (Stage 2). `DomainEntity` is sealed before lambda. |

### `SagaTemplate` Entry Points

```java
// 1. Start a saga
String txId = sagaTemplate
    .init(() -> entity)
    .configure(c -> c
        .transactionLifetime(Duration.ofHours(24))
        .defaultRestoreOnCrashDelay(Duration.ofMinutes(5))
        .idempotencyKey("order:" + req.getRequestId())) // or .idempotentOnTransactionId() / .withoutIdempotency()
    .startWith(FirstExecutor.class)
    .fireAndForget() // or .fireAndWait() -> returns TransactionRunResult
    .execute();      // or .executeReactive() (Mono) / .executeAsFuture() (CompletableFuture)

// 2. Resume a paused saga (from webhook controller, @KafkaListener, or admin UI)
sagaTemplate.resume(resumeKey, Duration.ofMinutes(15))
    .put("status", "SUCCESS")
    .putSecured("secret", crypto.encrypt(rawSecret))
    .fireAndForget() // or .fireAndWait()
    .execute();      // or .executeReactive() / .executeAsFuture()

// 3. Query current state on demand
TransactionState<OrderDomainEntity, SyncExecutionEvent<OrderDomainEntity>> state =
    sagaTemplate.getCurrentState(txId).fetch(); // or .fetchReactive() / .fetchAsFuture()
```

---

## 4. Reference Guides (Read On Demand)

Read only the reference file relevant to your current task:

- **Integration & Navigation Patterns (USIP & USNP)**: [usm-patterns.md](./references/usm-patterns.md) — Detailed mechanics of the 3 USIP patterns, Commit Barrier & replication durability, all 4 Step Managers (`ProcessStepManager`, `RevertStepManager`, `PreStepManager`, `PostStepManager`), 19-row Master Navigation Matrix, Query Pruning, and Reverse Autopilot.
- **Executors & Domain Entity Reference**: [executors-and-domain-entity.md](./references/executors-and-domain-entity.md) — `@SagaDomainEntity`, `UnknownPropertyArchive`, Up-Casting/Down-Casting, Field-Level Encryption, `AbstractDomainEntityMapperProvider`, `AbstractDomainEntityKeyGenerator`, `SagaUUID` & `SagaRegionResolver`, sealed `SagaExecutor` hierarchy, `ProcessContext`/`RevertContext`/`RevertHintStore`, exception builders & `compensateThisStep`.
- **SagaTemplate, Event Stores, Retry Subsystem & Observability**: [saga-template-and-config.md](./references/saga-template-and-config.md) — Full `SagaTemplate` API & `TransactionRunOutcome`, `TransactionEventListener`, starter properties, MySQL/PostgreSQL/SQL Partitioning/4-tier scaling ladder, Cassandra/ScyllaDB 5-tier recovery & `CassandraOptions`, Ring Coordinator Master/Slave/Connector, Disabled vs. Terminated transactions, TraceWindow, and Micrometer/Actuator metrics.
- **Working in `stacksaga-docs` Repository**: [docs-repo-guide.md](./references/docs-repo-guide.md) — Antora module layout, `docs/` (English) vs. `docs-zh/` (ignore unless requested), `xref:` conventions, and quick-example authoring guidelines.
