# SagaTemplate, Event Stores, Retry Subsystem & Observability

## 1. `SagaTemplate<DE>` & Event Listeners

### Starting (`init`) & Resuming (`resume`)
- **`configure(...)` staged builder** (all 3 required, compile-time enforced):
  1. `transactionLifetime(Duration)`: Max total age for retries/resumes before marking as a **Disabled Transaction**.
  2. `defaultRestoreOnCrashDelay(Duration)`: Delay without progress before orphaned transactions (pod `kill -9`/OOM) are restored.
  3. Idempotency choice: `withoutIdempotency()`, `idempotentOnTransactionId()`, or `idempotencyKey(String)` (max 255 chars, scoped per domain entity, recommended for HTTP retries/webhooks/brokers).
  4. Optional `.with(EventStoreOptions)` (e.g., `CassandraOptions.configure(c -> c.idempotencyCheck(ConsistencyMode.STRICT))`).
- **`fireAndForget()` vs `fireAndWait()`**:
  - `fireAndForget()`: Returns `transactionId` (`String`) or `Void` (for `resume`) as soon as admitted.
  - `fireAndWait()`: Returns `TransactionRunResult` (`transactionId()`, `outcome()`) when the active **run segment** stops (`COMPLETED`, `REVERTED`, `REVERT_FAILED`, `PAUSED`, `RETRY_PARKED`, `DUPLICATE`, `NOT_RESUMED`). Does **not** block during `pauseUntilResume` or retry waits. Essential for Kafka/RabbitMQ/SQS backpressure (`@KafkaListener` manual ACK or `CompletableFuture` return).
- **Caller execution style**:
  - `.execute()`: Blocking (Spring MVC; throws `IllegalStateException` on non-blocking WebFlux threads).
  - `.executeReactive()`: Returns lazy `Mono<...>` (WebFlux).
  - `.executeAsFuture()`: Returns `CompletableFuture<...>`.
- **Pulling state**: `sagaTemplate.getCurrentState(txId).fetch() | .fetchReactive() | .fetchAsFuture()`.
- **Resuming safely**: `InvalidTransactionResumeKeyException#isSafeToAcknowledge()` is `true` for `ALREADY_RESUMED`, `STALE_TRYOUT`, and `RETENTION_EXPIRED` — return `200 OK` to external webhooks so they stop retrying.
- **Secured `ResumeContext` entries**: Encrypt before passing to `.putSecured(key, cipher)`; read with `context.resumeContext().getSecured(key)`.

### `TransactionEventListener<DE>` / `ReactiveTransactionEventListener<DE>`
- Fires `onStateChanged(TransactionState)` after each Event Store commit.
- **At-most-once (`0` or `1`) semantics**: Crash right after DB commit skips notification; listener exceptions are logged and swallowed. Keep lightweight (UI/WebSocket/metrics). Never put business-critical logic here — use a `QueryExecutor`.

---

## 2. Core `stacksaga-spring-boot-starter` Properties

| Property | Default | Purpose |
| :--- | :--- | :--- |
| `stacksaga.domain-entity-scan` | `[]` | Comma-separated packages containing `@SagaDomainEntity` classes. |
| `stacksaga.instance.cluster` | — | Cluster name (must match across Orchestrator, Master, Slave). |
| `stacksaga.instance.region` | `default` | Region name (`default` = code `0`; custom requires `SagaRegionResolver` bean). |
| `stacksaga.instance.zone` | — | Availability zone metadata. |
| `stacksaga.scheduler.execution.parallelism` | CPU cores | Parallel scheduler `saga-exe` threads (also runs `ReactiveTransactionEventListener`). |
| `stacksaga.scheduler.blocking-execution.thread-cap` | `cores * 10` | Max threads for `saga-bl-exe` (`TransactionEventListener` & blocking calls). |
| `stacksaga.scheduler.graceful-shutdown-timeout-seconds` | `30` | Shutdown drain timeout. |

---

## 3. Event Stores (`stacksaga-database-support`)

Use the orchestrator's primary DB with a dedicated schema (database-per-service pattern). All SQL starters share `stacksaga.datasource.r2dbc.*`, `stacksaga.sql.transaction.recovery.*`, and `stacksaga.transaction.recovery-node.*`.

| Backend | Starter Artifact (`org.stacksaga`) | Notes & Requirements |
| :--- | :--- | :--- |
| **MySQL** | `stacksaga-mysql-reactive-support` | Uses R2DBC. Requires `utf8mb4` and `NO_BACKSLASH_ESCAPES` **disabled**. |
| **PostgreSQL** | `stacksaga-pg-reactive-support` | Uses R2DBC (`pg` short name). Requires `standard_conforming_strings=on`. Tested on PG 12+ / 16. |
| **SQL Partitions** | `stacksaga-sql-partition-support` | Run as a **separate dedicated runner (1 per DB engine)** or Docker image (`stacksaga/partition-runner-<engine>`) so app pods need DML only (`SELECT/INSERT/UPDATE/DELETE`) and avoid DDL lock contention. |
| **Cassandra / ScyllaDB** | `stacksaga-cassandra-reactive-support` | Configured via `stacksaga-cassandra.conf` (HOCON). Single keyspace, 4 Core tables (`es_transaction`, `es_transaction_tryout`, `es_frozen_transaction`, `stacksaga_schema_version`) + 5-Tier Tombstone-Free Recovery Directory (Even buckets = Retry, Odd buckets = Restore; Ternary-Window `<= W` read, `W+1` retry write, `W+K` watchdog). For ScyllaDB, exclude `com.datastax.oss:java-driver-core` and add `com.scylladb:java-driver-core`. `ConsistencyMode`: `STRICT` (Paxos LWT, default) vs `RELAXED_WITH_DEDUP`. |
| **Oracle** | *(Coming Soon)* | Under active development. |

- **Schema Verification**: Apps do **not** run DDL at startup; pre-flight check verifies `stacksaga_schema_version` (fails fast with `SchemaVersionMismatchException`). Obtain script from `db/stacksaga/<db>/schema.sql` or `StackSaga<Db>AutoConfiguration.getSchemaScript()`.
- **SQL High-Throughput 4-Tier Ladder**: (1) Shared R2DBC pool + daily partitioning -> (2) Separate bulkhead pools (roadmap) -> (3) Queue-Based Load Leveling (Kafka/RabbitMQ/SQS in front of `init`/`resume` using `fireAndWait()`) -> (4) Cassandra/ScyllaDB.

---

## 4. Distributed Retry Subsystem (Stage 2)

Decouples retry execution from ephemeral **Standard-Nodes** to stable **Retry-Nodes** without external distributed locks (Redis/Redlock not needed):
- **Three Components**:
  1. **Retry-Coordinator-Master** (`stacksaga-ring-coordinator-spring-boot-starter`, `instance-type=master` or Kubernetes StatefulSet `stacksaga.coordinator.deploy.index-based=true` where pod `0` = master): Divides 64-bit Murmur3 ring (`-2^63 .. 2^63-1`) across Slaves at second `:30` of each minute for the next minute; routes new Orchestrators via Round-Robin.
  2. **Retry-Coordinator-Slave** (`instance-type=slave`): Connects to Master via RSocket (`tcp`), subdivides its slice across connected Retry-Nodes.
  3. **Orchestrator Retry-Node** (`stacksaga-ring-coordinator-connector`, `stacksaga.coordinator.connector.enabled=true`): Polls sealed windows in its assigned token range and claims rows atomically (`SKIP LOCKED` on SQL; pickup claim + run-epoch fencing LWT on Cassandra).
- **Disabled vs. Terminated Transactions**:
  - **Disabled**: `transactionLifetime` expired before completion (primary or revert flow).
  - **Terminated (`REVERT_FAILED`)**: Compensation (`doRevert`/`PreExecutor`/`PostExecutor`) threw a non-retryable error or exhausted retries. Halts immediately; requires operator inspection and manual restore.

---

## 5. Observability: TraceWindow & Metrics (Stage 3)

- **TraceWindow Connector**: Add `stacksaga-trace-window-connector-servlet` (MVC) or `stacksaga-trace-window-connector-webflux` (WebFlux).
  - Properties (`stacksaga.trace-window.*`): `enable-api` (`false`), `secure-api` (`true` -> Dual-Token check with StackSaga Central via `access-token`), `connector-port` (optional dedicated admin port), `connector-ssl-bundle`, `auto-configure-security`.
  - Modes: **Direct Mode** (`{host:port}/{api-path}`) vs **Gateway Mode** (`{host:port}/{service-name}/{api-path}`).
  - Handshake probe: `GET /stacksaga/api/v1/welcome`. Protected `__ss_sec:*` entries are stripped from `/stacksaga/api/v1/transaction/execution/binary`.
- **Metrics & Actuator**: Add `stacksaga-spring-boot-starter-metrics` + `spring-boot-starter-actuator` + Micrometer registry (`stacksaga.metrics.*`).
  - Exposes `/actuator/stacksaga` (sub-selectors: `instance`, `domains`, `pool`, `retry`, `schedulers`, `eventstore`) and `/actuator/health` (`stacksaga` component).
  - Key metrics: `stacksaga.transactions.{started,init,paused,resumed,pause.duration,terminated,duration,active}`, `stacksaga.step.duration`, `stacksaga.executor.errors`, `stacksaga.retry.{invocations,lag,fetches,dispatched}`, `stacksaga.db.operations`, `stacksaga.r2dbc.pool.*`, `stacksaga.scheduler.tasks.*`.
