# Unified Saga Model: Integration (USIP) & Navigation (USNP) Patterns

StackSaga's **Unified Saga Model (USM)** separates **how a step talks to the outside world (USIP)** from **where the workflow routes next (USNP)**.

```
[ Execute Span ] ──► [ Persist / Commit Timing (USIP) ] ──► [ Destination ] ──► [ Workflow Graph Routing (USNP) ]
```

---

## 1. Pillar 1: Unified Saga Integration Patterns (USIP)

### Pattern 1: Direct Synchronous Integration (`Sync-Continuous`)
- **Use for**: Local DB (JPA/R2DBC), fast REST/gRPC (`< 500ms`), or publish-without-waiting (produce to broker, await ACK `.get()`, throw `RetryableExecutorException` on failure, return `.asSync().noPause()`).
- **Styles**: Imperative (`CommandExecutor` / `QueryExecutor`) or non-blocking (`ReactiveCommandExecutor` / `ReactiveQueryExecutor` returning `Mono`).
- **Commit timing**: SEC persists `DomainEntity` mutations and `SUCCESS` step event *immediately after* `doProcess()` returns.
- **Limitation**: Never use for long external waits (human approvals, redirects). Holding HTTP connections or reactive streams across pods fails on timeouts or restarts.
- **No DB transaction around `doProcess()`**: SEC never wraps `doProcess()` in a DB transaction; a crash between the remote call and the Event Store commit re-executes the step using the same `idempotencyKey`.

### Pattern 2: Correlated Park-and-Resume (`Sync-Paused`)
- **Use for**: 3D-Secure redirects, payment sessions, HITL manager approvals, physical delays (e.g., kitchen prep) where you need to save an initial session token/URL into `DomainEntity` before parking.
- **Flow**:
  1. `doProcess()` calls external API, obtains `stepManager.getResumeKey()` (`transactionId:tryoutId`), saves initial response fields to `currentDomainEntityState()`, and returns `.asSync().pauseUntilResume(duration).resumeToNextExecutor(...)`.
  2. SEC marks transaction `PAUSED` (`is_paused = 1`), stores the step with `ExecutionStatus.NOT_YET`, and **releases 100% of threads/memory/connections**.
  3. External trigger (HTTP webhook, `@KafkaListener`, `@RabbitListener`, UI button) calls `sagaTemplate.resume(resumeKey, retentionDuration)...`.
  4. SEC validates `resumeKey`, transitions the parked step to `ExecutionStatus.SUCCESS`, and invokes the target executor with `ResumeContext`.
- **Stale & Duplicate Protection**: Timeout re-execution allocates a new `tryoutId` and new `resumeKey`. Duplicate or late callbacks raise `InvalidTransactionResumeKeyException` (check `#isSafeToAcknowledge()` to return `200 OK` idempotently).
- **Critical Hazard — Fast-Callback Race Condition**: Pattern 2 runs **Network Call Out -> Commit PAUSED**. If a downstream system replies in `< 5ms` (before the Event Store commit finishes), the resume callback arrives to no `PAUSED` record and is rejected, stranding the saga. **Never use Pattern 2 for Kafka/RabbitMQ or fast fire-and-forget APIs.**

### Pattern 3: Two-Stage Lazy Dispatch (`Async-Paused: Commit Barrier`)
- **Use for**: Apache Kafka, RabbitMQ, AWS SQS, or any fast HTTP fire-and-forget endpoint where replies can arrive within milliseconds.
- **Flow (Commit Barrier)**:
  1. **Stage 1**: `doProcess()` prepares `DomainEntity` state and returns `.asAsync().invoker(resumeKey -> ..., retryDuration, RetryEx.class).pauseUntilResume(waitDuration).resumeToNextExecutor(...)` (or `.reactiveInvoker(...)` returning `Mono<?>`). SEC commits `PAUSED` + `resumeKey` (`ExecutionStatus.NOT_YET`) to the Event Store **FIRST**.
  2. **Stage 2**: Only after the DB commit succeeds does SEC invoke the `invoker` lambda with the committed `resumeKey`.
- **Invoker Contract**:
  - **Entity Immutability**: `DomainEntity` is sealed before Stage 2; mutations inside `invoker` are lost. Store broker results later via `ResumeContext` on resume.
  - **Await Broker ACK**: In imperative `.invoker(...)`, wait on futures (e.g., `kafkaTemplate.send(...).get()`) so send failures are caught.
  - **Retries**: Immediate in-memory retries are your responsibility inside the lambda. Throwing the declared exception type (`RetryEx.class`) keeps the saga parked (`is_paused = 1`), clears `resume_key` temporarily, and schedules a Tier-2 retry after `retryDuration`. Any other exception starts compensation (and if this happens on a re-invocation, the step's own `doRevert()` runs first).
  - **Forward `idempotencyKey`**: A re-executed step gets a new `resumeKey`, so include `context.idempotencyKey()` in the message key/header for consumer deduplication.
  - **Database Replication Durability**: The commit barrier relies on the Event Store acknowledgment surviving failover. Use synchronous/semi-sync replication on SQL (or quorum covering failover target on Cassandra).

---

## 2. Pillar 2: Unified Saga Navigation Patterns (USNP)

Instead of XML/JSON DAGs, StackSaga encodes transitions through **4 staged Step Managers**:
`Stage 1: Event (.success("NAME"))` -> `Stage 2: Mode (.asSync() / .asAsync())` -> `Stage 3: Lifecycle (.noPause() / .pauseUntilResume(d) / .invoker(...))` -> `Stage 4: Destination`.

### Forward Navigation (`ProcessStepManager<DE>`)
- **Executor to Executor**: `.toNextExecutor(Next.class)` or `.resumeToNextExecutor(Next.class)` — accepts any `CommandExecutor` or `QueryExecutor` polymorphically.
- **Dynamic Content Branching**: Evaluate `context.currentDomainEntityState()` in Java and pass `Class<? extends SagaExecutor<DE>>` to `.toNextExecutor(nextStep)`.
- **Terminal Completion**: `.noPause().complete()` or `.pauseUntilResume(d).resumeToComplete()`.
- **Failure Pivot**: Throw `NonRetryableExecutorException` to halt forward flow and start **Reverse Autopilot**.

### Deterministic Reverse Autopilot (`RevertStepManager`, `PreStepManager`, `PostStepManager`)
- Developers **never** choose rollback targets manually during `doRevert()`.
- SEC inspects the Event Store history and unwinds completed `CommandExecutor`s in strict **LIFO** order via `.toNextDefaultExecutor()` / `.resumeToNextDefaultExecutor()`.
- **Query Pruning**: `QueryExecutor` steps have no `doRevert()` and are automatically skipped during rollback.
- **Pre/Post Compensation Hooks**: Attach `@StartPreExecutor(FirstPre.class)` and/or `@StartPostExecutor(FirstPost.class)` on the host command's `doRevert()`.
  - Preceding unwinding order for Step `N+1` -> Step `N`:
    - `StepN+1.doRevert()` (or `StepN+1.LastPostExecutor`) -> `StepN.FirstPreExecutor` (if present) -> ... -> `StepN.doRevert()` -> `StepN.FirstPostExecutor` (if present) -> ... -> Step `N-1`.

### 19-Row Master Navigation Matrix

| Step Manager | Mode | Source | Target | Fluent Chain |
| :--- | :--- | :--- | :--- | :--- |
| `ProcessStepManager` | Sync-Continuous | Command / Query | Command / Query | `.asSync().noPause().toNextExecutor(Next.class)` |
| `ProcessStepManager` | Sync-Continuous | Any | Dynamic Branch | `.asSync().noPause().toNextExecutor(cond ? A.class : B.class)` |
| `ProcessStepManager` | Sync-Continuous | Any | Complete | `.asSync().noPause().complete()` |
| `ProcessStepManager` | Sync-Paused | Command / Query | Command / Query | `.asSync().pauseUntilResume(d).resumeToNextExecutor(Next.class)` |
| `ProcessStepManager` | Sync-Paused | Command | Complete | `.asSync().pauseUntilResume(d).resumeToComplete()` |
| `ProcessStepManager` | Async-Paused | Command | Command / Query | `.asAsync().invoker(...).pauseUntilResume(d).resumeToNextExecutor(Next.class)` |
| `RevertStepManager` | Sync-Continuous | Command `doRevert` | Preceding Command | `.asSync().noPause().toNextDefaultExecutor()` |
| `RevertStepManager` | Sync-Paused | Command `doRevert` | Preceding Command | `.asSync().pauseUntilResume(d).resumeToNextDefaultExecutor()` |
| `RevertStepManager` | Async-Paused | Command `doRevert` | Preceding Command | `.asAsync().invoker(...).pauseUntilResume(d).resumeToNextDefaultExecutor()` |
| `PreStepManager` | Sync-Continuous | `PreExecutor` | Parent `doRevert` | `.asSync().noPause().toNextDefaultExecutor()` |
| `PreStepManager` | Sync-Continuous | `PreExecutor` | `PreExecutor` | `.asSync().noPause().toNextPreExecutor(NextPre.class)` |
| `PreStepManager` | Sync-Paused | `PreExecutor` | Parent `doRevert` | `.asSync().pauseUntilResume(d).resumeToNextDefaultExecutor()` |
| `PostStepManager` | Sync-Continuous | `PostExecutor` | Preceding Command | `.asSync().noPause().toNextDefaultExecutor()` |
| `PostStepManager` | Sync-Continuous | `PostExecutor` | `PostExecutor` | `.asSync().noPause().toNextPostExecutor(NextPost.class)` |
| `PostStepManager` | Sync-Paused | `PostExecutor` | Preceding Command | `.asSync().pauseUntilResume(d).resumeToNextDefaultExecutor()` |

*(Reactive variants use the exact same `StepManager` fluent calls inside `Mono.just(...)` / `.map(...)`.)*
