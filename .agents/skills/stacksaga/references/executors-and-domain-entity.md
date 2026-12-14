# Domain Entity & Saga Executors Reference

## 1. Domain Entity (`@SagaDomainEntity`)

The `DomainEntity` (`org.stacksaga.api.DomainEntity`) is both the **aggregate state carrier** across steps and the **Saga Domain Identifier** (class type binds `SagaTemplate`, Executors, Listeners, and Event Store records).

- **Not a Spring Bean**: Register packages via `stacksaga.domain-entity-scan=com.example.domain`.
- **Constructor Rule**: Provide a no-arg constructor calling `super(MyDomainEntity.class)` for startup validation and Jackson deserialization.
- **Logical Name Rule**: `@SagaDomainEntity(name = "...", version = @SagaDomainEntityVersion(major=1, minor=0, patch=0))`. You can safely rename/move the Java class/package, but **never change `name`** once transactions are persisted (changing it causes `DomainEntityNameNotFoundException` `SS_1007`, breaks idempotency scoping, and splits telemetry).

```java
@Getter @Setter
@SagaDomainEntity(name = "OrderDomainEntity", version = @SagaDomainEntityVersion(major = 1, minor = 0, patch = 0))
public class OrderDomainEntity extends DomainEntity {
    @JsonProperty("order_id") private String orderId;
    @JsonProperty("items") private List<ItemDetail> items;

    protected OrderDomainEntity() { super(OrderDomainEntity.class); }

    @Getter @Setter @NoArgsConstructor
    public static class ItemDetail extends UnknownPropertyArchive {
        @JsonProperty("sku") private String sku;
    }
}
```

### Schema Evolution (Up-Casting & Down-Casting)
- **Up-Casting (adding fields)**: Handled automatically by Jackson; older snapshots deserialize with `null`/default values for new fields.
- **Down-Casting (removing fields)**: `DomainEntity` extends `UnknownPropertyArchive`. Removed root fields are automatically preserved in `getMissingProperties()`. **Every nested static class must also extend `UnknownPropertyArchive`**, or startup fails with `MissingPropertyCollectorException`. Never use `@JsonIgnoreProperties(ignoreUnknown = true)` (it silently drops legacy data needed by retries/reverts). Never change the type of an existing field (add a new field instead).
- **Version checks in Executors**: Use `entity.compare("1.1.0") < 0`, `entity.isInitializedVersionBetween(...)`, or `entity.getRealVersionAsString()` to branch on the transaction's initial version.

### Securing Sensitive Data (Field-Level Encryption)
- Store **already-encrypted ciphertext** in fields; keep default getter/setter pass-through (StackSaga clones the entity via `JsonMapper.convertValue(...)` before each step, so encrypting inside a getter would double-encrypt).
- Put `@JsonIgnore` on custom decrypting helper accessors (`getDecryptedPassword(CryptoService)`) — never put `@JsonIgnore` directly on fields needed across steps (they become `null` on retry/pause/revert).
- Alternatively, register a custom Jackson 3 `tools.jackson.databind.json.JsonMapper` via `@Component` extending `AbstractDomainEntityMapperProvider` (`@SagaDomainEntity(..., mapper = MyMapperProvider.class)`).

### Key Generation, `SagaUUID` & `SagaRegionResolver`
- **Transaction ID (`SagaUUID`)**: `<prefix>-<UUIDv7>`. Default prefix is the first 4 lowercase letters of `@SagaDomainEntity(name)` (`DefaultDomainEntityKeyGenerator`). Custom prefixes (`[a-z0-9-]`, lowercase) and custom `generateIdempotencyKey(SafeIdempotentInput, UnSafeIdempotentInput)` can be provided via `@Component` extending `AbstractDomainEntityKeyGenerator` (`keyGen = MyKeyGen.class`).
  - Always derive step idempotency keys solely from `SafeIdempotentInput` (`transactionId`, `currentExecutionName`, `executionMode`), never `UnSafeIdempotentInput`. When changing key formulas across releases, increment `@SagaDomainEntityVersion` and branch on `unSafeIdempotentInput.domainEntity().compare(...)`.
- **12-Bit Region Encoding & `SagaRegionResolver`**: `UUIDv7` embeds the 12-bit numeric region code in `rand_a` (`0` = `"default"`, `1..4095` = custom regions; extract via `SagaUUID.regionOf(uuid)`).
  - If `stacksaga.instance.region` is anything other than `default`, you **must** declare a bijective `org.stacksaga.api.SagaRegionResolver` Spring `@Bean` shared identically across all Orchestrators, Ring Coordinators, and Connectors (verified round-trip at startup; mismatch throws `ValidationException`).

---

## 2. Saga Executors (`@SagaExecutor`)

Java 21 **sealed interface hierarchy** rooted at `SagaExecutor<DE>`:

| Role | Blocking Interface | Reactive Interface | Methods |
| :--- | :--- | :--- | :--- |
| **Command** | `CommandExecutor<DE>` | `ReactiveCommandExecutor<DE>` | `doProcess(ProcessContext, ProcessStepManager)` + `doRevert(RevertContext, RevertStepManager)` |
| **Query** | `QueryExecutor<DE>` | `ReactiveQueryExecutor<DE>` | `doProcess(ProcessContext, ProcessStepManager)` only (skipped on rollback) |
| **Pre-Hook** | `PreExecutor<DE, E>` | `ReactivePreExecutor<DE, E>` | `doRevert(RevertContext, PreStepManager)` — runs before host command `E.doRevert()` |
| **Post-Hook** | `PostExecutor<DE, E>` | `ReactivePostExecutor<DE, E>` | `doRevert(RevertContext, PostStepManager)` — runs after host command `E.doRevert()` |

Annotation: `@SagaExecutor(executeFor = "order-service", value = "uniqueBeanName")` (treat `value` as permanent while transactions are in flight).

### Context Contracts
- **`ProcessContext<DE>`**:
  - `currentDomainEntityState()`: Restored snapshot; mutate in `doProcess()` before returning `StepManager`.
  - `idempotencyKey()`: Retry-stable per-step key; forward as `Idempotency-Key` header / message key / unique DB key.
  - `resumeContext()`: Read-only callback data from `sagaTemplate.resume(...)` (`get("key")` -> `Optional<String>`, `getSecured("key")`).
- **`RevertContext<DE>`**:
  - `finalDomainEntityState()`: **Read-only** snapshot frozen at forward failure.
  - `primaryExecutionException()`: The `NonRetryableExecutorException` that triggered rollback.
  - `revertHintStore()`: Mutable backward key-value store persisted across `PreExecutor` -> `doRevert()` -> `PostExecutor` -> preceding commands. Use `putSecured(key, encryptedVal)` / `getSecured(key)` for caller-encrypted secrets (stored under `__ss_sec:<key>`, filtered out of TraceWindow `/execution/binary`).
  - `idempotencyKey()`: Retry-stable key for *this* revert execution.
  - `primaryExecutionIdempotencyKey()`: Key used by the host command's forward `doProcess()` (use it to look up/cancel/refund the remote resource).
  - `resumeContext()`: Callback data if `doRevert()` paused via `pauseUntilResume(...)`.

### Keeping Bulky/Sensitive Step Data Locally
- If main action is **local DB**: save scratch data and main mutation in one local DB transaction.
- If main action is **remote**: upsert scratch data first, keyed by `(transactionId, executor)`, private to this saga (never read by other business flows), then make the remote call.

---

## 3. Exception Handling & `compensateThisStep`

| Exception | `doProcess` | `doRevert` | Effect |
| :--- | :---: | :---: | :--- |
| `RetryableExecutorException` | Yes | Yes | Parks transaction for Retry Subsystem (`RetryableExecutorException.of(ex)`). |
| `NonRetryableExecutorException` | Yes | **NO** | Stops forward flow, starts LIFO reverse compensation. |
| Uncaught `RuntimeException` | Wrapped | **Fatal** | In `doProcess`: wrapped as non-retryable with `compensateThisStep(true)`. In `doRevert`: halts saga immediately as `REVERT_FAILED` (`Terminated`). |

### Staged `NonRetryableExecutorException` Builder
```java
throw NonRetryableExecutorException
    .buildWith(ex)                                     // 1. Cause
    .withEvent("PAYMENT_DECLINED")                     // 2. Event name (or .withDefaultEvent())
    .reexposeOnUnexpectedCrash(Duration.ofMinutes(10)) // 3. Or .withDefaultReexposeOnUnexpectedCrash()
    .compensateThisStep(true)                          // 4. Whether own doRevert() runs on re-execution/unclassified failure
    .put("reason", "insufficient_funds")               // Optional metadata
    .build();
```
- **`compensateThisStep(boolean)` semantics**:
  - First attempt explicitly throws `NonRetryableExecutorException`: own `doRevert()` is **not** run (reverts prior steps).
  - Unclassified exception escaped on first attempt, OR a **re-execution** (after retry or expired pause) throws `NonRetryableExecutorException` with `compensateThisStep(true)`: own `doRevert()` **runs first** because an earlier attempt may have applied remotely. Write `doRevert()` to tolerate "not found" using `context.primaryExecutionIdempotencyKey()`.
