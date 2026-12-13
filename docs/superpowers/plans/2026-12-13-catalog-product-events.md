# Catalog Product Events Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close out the uncommitted outbox work, then make catalog publish product events to Kafka (roadmap Phase 2, "Catalog publishes product events").

**Architecture:** A MongoDB implementation of the existing `IOutboxStore` lives in a new building block, so the existing relay (`OutboxPublisher`, `OutboxRelay`, `OutboxMaintenance`) is reused unchanged. Catalog writes the product and its outbox rows in one MongoDB transaction.

**Tech Stack:** .NET 8, MongoDB.Driver (replica set `rs0`), Confluent.Kafka, xUnit, Testcontainers.

**Spec:** `docs/features/F03-product-catalog.md` section 5 and BR-10; `docs/04-messaging-and-events.md`.

## Global Constraints

- Repo `stackshop-backend`, branch `develop`: run `git switch develop`, then `git branch --show-current`, before the first edit (`.claude/rules/branching.md`).
- Commit and push only when the user asks. Never push to `main`.
- Topics: `catalog.product-events` and `catalog.product-snapshot` (compacted), both keyed by productId. Both exist already (`stackshop-infra/local/init/kafka/create-topics.sh`).
- Event types: `catalog.product-created.v1`, `catalog.product-updated.v1`, `catalog.product-price-changed.v1`, `catalog.product-deleted.v1`.
- A missing or unreachable broker never fails start-up, requests or `/health/ready`.
- Services reference only `building-blocks/*` and contracts. `Catalog.Application` gets no MongoDB or Kafka reference.
- Never log payloads.

## Review Focus

- A brand rename changes many products at once. Each one should publish `product-updated` with a higher version (Task 4).
- A save that fails (duplicate SKU or slug, stale `If-Match`) should leave no outbox row (Task 4).
- A new or removed variant, or an unchanged price, should publish no `price-changed` (Task 3).
- Two catalog replicas should not publish one product's events out of order (Task 2).
- Several events written in the same millisecond should publish in the order they were written (Task 2).

**Not in this plan:** publishing snapshots for products that already exist. F04 needs it for its reindex, so it belongs to the F04 plan.

---

### Task 1: Close out the outbox work

**Files:**
- Modify: `stackshop-backend/.github/workflows/ci.yml`

**Interfaces:**
- Produces: CI job `messaging`, part of the `ci-ok` required check.

- [ ] **Step 1: Add the `messaging` job**

Same setup steps as the `architecture` job. It always runs. Run `dotnet test tests/BuildingBlocks.Messaging.Tests -c Release` and `dotnet test tests/BuildingBlocks.Messaging.IntegrationTests -c Release`. Add `messaging` to `ci-ok.needs`.

- [ ] **Step 2: Rebuild services when their tests' shared code changes**

In the `detect` regex, add `tests/BuildingBlocks\.` next to `tests/Architecture\.Tests/`.

- [ ] **Step 3: Verify**

Run: `dotnet test StackShop.Backend.sln -c Release` (Docker running)
Expected: all pass, at least 363 tests.
Run: `dotnet format StackShop.Backend.sln --verify-no-changes`
Expected: exit code 0.

- [ ] **Step 4: Commit and push, only on the user's yes**

Backend: `feat(identity): publish outbox events to Kafka`. Infra: `feat(monitoring): add outbox alerts, dashboard and identity Kafka config`. Both to `develop`. Leave the docs repo (`main`) uncommitted unless asked. CI on `develop` must be green before Task 2 is pushed.

### Task 2: MongoDB outbox building block

**Files:**
- Create: `building-blocks/BuildingBlocks.Messaging.Mongo/` with `BuildingBlocks.Messaging.Mongo.csproj`, `MongoOutbox.cs`, `MongoOutboxDocument.cs`, `MongoOutboxStore.cs`, `MongoOutboxExtensions.cs`
- Modify: `StackShop.Backend.sln`
- Test: `tests/BuildingBlocks.Messaging.IntegrationTests/MongoOutboxStoreTests.cs`

**Interfaces:**
- Consumes: `IOutboxStore`, `IOutboxBatch`, `OutboxRecord`, `OutboxFailure`, `OutboxOptions`, `AddKafkaMessaging`.
- Produces:
  - `record NewOutboxMessage(string AggregateType, string AggregateId, string Topic, string EventType, string Payload)`
  - `MongoOutbox.AddAsync(IClientSessionHandle session, IReadOnlyList<NewOutboxMessage> messages, CancellationToken ct)`
  - `MongoOutbox.EnsureIndexesAsync(CancellationToken ct)`
  - `MongoOutboxStore : IOutboxStore`
  - `IServiceCollection AddMongoOutboxRelay(this IServiceCollection services, IConfiguration config, string source)`; needs a registered `IMongoDatabase`.

- [ ] **Step 1: Write the failing tests** (Testcontainers `mongo:7` with `WithReplicaSet()`)

| Test | Assert |
|---|---|
| `Batch_KeepsWriteOrder_WhenRowsShareAnInstant` | 3 rows added in one call with a fixed clock come back in the same order |
| `Batch_SkipsAggregate_WaitingForRetry` | after a failure with a future `NextAttemptAt`, neither that row nor later rows of the aggregate return |
| `SecondStore_GetsNull_WhileFirstHoldsBatch` | second `LockBatchAsync` returns null |
| `ExpiredLease_IsTakenOver` | with the clock past the lease, the second store gets the rows |
| `AbortedTransaction_LeavesNoRow` | `CountPendingAsync` returns 0 |
| `DeleteProcessed_RespectsLimit` | 3 old processed rows, limit 2, returns 2 |

- [ ] **Step 2: Run them, expect failure**

Run: `dotnet test tests/BuildingBlocks.Messaging.IntegrationTests --filter MongoOutboxStoreTests`
Expected: build error, `MongoOutboxStore` not found.

- [ ] **Step 3: Implement**

- Collections `outbox_messages` and `outbox_locks`. Guids stored as strings, matching `CatalogDb`.
- Order by a stored `occurredTicks` = clock ticks + index in the call, then `_id`. A MongoDB date keeps only milliseconds.
- `Headers` JSON carries the same keys identity writes (`traceparent`, `correlationId`).
- Single active relay: a lease document `_id = "outbox-relay"`, 60 s, renewed every 20 s while a batch is held, released on dispose. A duplicate-key error on the upsert means another relay holds it.
- Index `{ processedAt: 1, occurredTicks: 1 }`.

- [ ] **Step 4: Run the tests, expect 6 passed**

### Task 3: Catalog event payloads and contracts

**Files:**
- Create: `services/catalog/src/Catalog.Application/Events/ProductEvents.cs`
- Create: `contracts/events/catalog.product-{created,updated,price-changed,deleted}.v1.schema.json`
- Test: `services/catalog/tests/Catalog.Tests/ProductEventsTests.cs`

**Interfaces:**
- Consumes: `Product`, `Variant`.
- Produces:
  - `record ProductEvent(string Topic, string EventType, Guid ProductId, string Payload)`
  - `ProductEvents.Created(Product product, string currency)`
  - `ProductEvents.Changed(Product product, IReadOnlyDictionary<string, decimal> oldPrices, string currency)`
  - `ProductEvents.Archived(Product product, string currency)`
  - each returns `IReadOnlyList<ProductEvent>`; `oldPrices` is SKU to price before the change.

Events per case:

| Case | `product-events` | `product-snapshot` |
|---|---|---|
| Created | `created` | `created` |
| Changed | `updated`, plus one `price-changed` per SKU whose price differs | `updated` |
| Archived | `deleted` | `updated` (status `archived`, no tombstone) |

Payloads (camelCase):
- snapshot: `productId, slug, name, status (draft|published|archived), brand{id,name,slug}|null, categoryIds, categoryPath, description, attributes, options, variants[], images, tags, rating, minPrice, currency, version, createdAt, updatedAt, publishedAt`
- price-changed: `productId, sku, oldPrice, newPrice`
- deleted: `productId`

- [ ] **Step 1: Write the failing tests**

`F03_BR10_PriceChange_EmitsOneEventPerChangedSku`, `NewRemovedOrSamePriceVariant_EmitsNoPriceChanged`, `Archive_EmitsDeletedAndArchivedSnapshot`, `Snapshot_CarriesVersionAndStatus`. Assert the topic, event type and payload fields from the tables above.

- [ ] **Step 2: Run, expect failure** (`dotnet test services/catalog/tests/Catalog.Tests --filter ProductEventsTests`)
- [ ] **Step 3: Implement `ProductEvents` and write the four schemas** (same style as `identity.user-registered.v1.schema.json`)
- [ ] **Step 4: Run, expect pass**

### Task 4: Catalog writes events in the same transaction

**Files:**
- Modify: `Catalog.Application/Abstractions/Abstractions.cs`, `Products/ProductServices.cs` (`ProductWriter`), `Products/ProductHandlers.cs` (`CreateProductHandler`), `Brands/BrandHandlers.cs` (`UpdateBrandHandler`)
- Modify: `Catalog.Domain/Product.cs` (remove the BR-10 TODO)
- Modify: `Catalog.Infrastructure/Persistence/Repositories.cs`, `CatalogDb.cs`, `DependencyInjection.cs`, `Catalog.Infrastructure.csproj`
- Modify: `services/catalog/Catalog.sln`, `Catalog.Api/appsettings.Development.json`, `docker-compose.yml`
- Test: `services/catalog/tests/Catalog.IntegrationTests/OutboxWriteTests.cs`; update the fake repository in `Catalog.Tests/ApplicationTests.cs`

**Interfaces:**
- Consumes: Task 2 `MongoOutbox`, `NewOutboxMessage`, `AddMongoOutboxRelay`; Task 3 `ProductEvents`.
- Produces:
  - `InsertAsync(Product product, IReadOnlyList<ProductEvent> events, CancellationToken ct)`
  - `ReplaceAsync(Product product, long expectedVersion, IReadOnlyList<ProductEvent> events, CancellationToken ct)`
  - `UpdateBrandRefAsync(BrandRef brand, DateTime now, Func<Product, IReadOnlyList<ProductEvent>> eventsFor, CancellationToken ct)`
  - `Product.RefreshBrand(BrandRef brand, DateTime now)`: sets the brand and bumps `Version` and `UpdatedAt`.

- [ ] **Step 1: Write the failing integration tests**

| Test | Assert on `outbox_messages` |
|---|---|
| `CreateProduct_WritesCreatedToBothTopics` | 2 rows, `aggregateId` = productId |
| `ChangePrice_WritesUpdatedPriceChangedAndSnapshot` | 3 new rows, `oldPrice` and `newPrice` correct |
| `DuplicateSku_WritesNoRow` | row count unchanged, response 409 |
| `StaleIfMatch_WritesNoRow` | row count unchanged, response 412 |
| `BrandRename_PublishesEveryProductWithHigherVersion` | 2 products, 2 `updated` per topic, version + 1 each |

- [ ] **Step 2: Run, expect failure** (`dotnet test services/catalog/tests/Catalog.IntegrationTests --filter OutboxWriteTests`)
- [ ] **Step 3: Implement**

Use `session.WithTransactionAsync` for the product write plus `MongoOutbox.AddAsync`. `ProductWriter` records prices before `mutate` and picks `Archived` when the status has just become archived, otherwise `Changed`. Cache invalidation stays after the commit. Register `IMongoDatabase` and call `AddMongoOutboxRelay(config, "catalog")`. Config: `Kafka__BootstrapServers: kafka:9092` (compose), `localhost:9092` (Development).

- [ ] **Step 4: Run the whole catalog solution, expect all pass**

Run: `dotnet test services/catalog/Catalog.sln`

### Task 5: Live check and docs

**Files:**
- Modify: `docs/04-messaging-and-events.md`, `docs/03-data-architecture.md`, `docs/features/F03-product-catalog.md`, `docs/10-roadmap.md`

- [ ] **Step 1: Run the stack** (infra with `--profile messaging`, backend with `up -d --build`), then change a product price in the admin app.

Expected in Kafka UI (:8085): `product-updated` and `product-price-changed` on `catalog.product-events`, `product-updated` on `catalog.product-snapshot`, key = productId.

- [ ] **Step 2: Stop Kafka, save a product, start Kafka**

Expected: the save succeeds, and the event arrives after Kafka is back.

- [ ] **Step 3: Check `outbox_pending_messages{job="catalog"}` in Prometheus returns 0.** The existing three outbox alerts group by `job`, so they need no change.
- [ ] **Step 4: Update the four docs** and tick "Catalog publishes product events" in the roadmap.
