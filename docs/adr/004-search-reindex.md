# ADR-004: How the search index is rebuilt

- **Status:** Accepted
- **Date:** 2026-12-16
- **Related features:** F04 (US-04.6, AC-6)

## Context

The Elasticsearch index is a copy of catalog's published products. It must be rebuildable (new mapping, lost events, products older than the event stream) while search keeps serving and catalog keeps changing. Search may not read catalog's database.

## Options considered

1. **Replay the compacted topic `catalog.product-snapshot`.** No new API. But products created before the outbox existed are not on the topic, and the job has no clean "done" point or total for progress.
2. **Read a paginated export from catalog over internal REST, and let consumers write to both indices while the job runs.** One new internal endpoint and one alias lookup per consumed event.
3. **Read the export, pause the consumers, swap, resume.** Simpler writes, but search goes stale for the length of the rebuild and every replica must be coordinated.

## Decision

Option 2.

1. Create `products-v<timestamp>` with the temporary alias `products-rebuild`. From this moment the Kafka consumer writes every upsert and delete to that index first, then to `products`.
2. Page through `GET /internal/v1/products/snapshots` on catalog (published products, keyset pagination by id, same shape as `catalog.product-updated.v1`) and `_bulk` them in with `version_type=external`. A copy that is older than what an event already wrote gets a 409 and is skipped.
3. In one `_aliases` request: add `products` to the new index, remove `products-rebuild`, `remove_index` the old one.
4. On any failure, delete the new index. A rebuild that exported zero products counts as a failure.

Job state, progress and the single-run lock are in Redis.

## Consequences

- Positive: no downtime, no paused consumers, and the same job fills an empty index on a new environment.
- Negative / trade-offs: the old index is deleted in the swap, so there is no one-click rollback (run the job again). Every consumed event costs one extra alias lookup. A delete during the rebuild relies on Elasticsearch tombstones (`index.gc_deletes`, 24h), so a rebuild must finish well inside that window.
- Follow-up actions: `/internal/*` is not routed by the gateway; keep it off the public ingress and restrict it with a NetworkPolicy in Kubernetes. When F05 adds `inStock`, the export or the job must supply it too.
