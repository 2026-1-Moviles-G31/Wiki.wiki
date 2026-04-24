# Sprint 3 Deliverable

## Eventual Connectivity strategies

## Business Questions

## Multi-threading/Concurrency strategies

##  Local storage strategies

## Caching strategies

### Flutter - Usage Analytics Caching strategy (Miguel Reina)

To ensure no user events are lost between sessions or network failures, `AnalyticsIsolateWorker` 
implements a three-layer caching strategy backed by SQLite. Events are durably persisted locally 
as soon as they are captured, held in memory for efficient batching, and periodically flushed to 
the backend with automatic retry on failure.

#### Layer 1 - Immediate persistence
Every time a new event is received, it is instantly written to SQLite via `dao.insert()`. 
This guarantees that no event is lost if the app is unexpectedly closed or crashes before the next flush.

#### Layer 2 - In-memory queue
`_eventQueue` acts as a RAM mirror of the persisted events. It tracks what needs to be sent 
on the next flush without requiring a DB read on every tick, keeping the flush logic fast and lightweight.

#### Layer 3 - Periodic flush with rollback
Every X seconds, the worker attempts to send all queued events to the backend in a single batch. 
On success, the local DB is wiped via `dao.deleteAll()`. On failure, the events remain safely 
in the DB and the flush is automatically retried on the next timer tick.

```mermaid
flowchart TD
    A([App startup]) --> B[FeatureUsageDAO.init\nOpens DB on main isolate]
    B --> C[_loadPersistedQueue\nReads saved events from DB]
    C --> D[_eventQueue in memory\nRAM queue on the isolate]
    D -->|new event| E[handleEvent\nAppends to _eventQueue]
    E --> F[_persistEvent\ndao.insert → SQLite]
    F -->|timer tick| G[_flushQueue\nPOST /analytics/events]
    G -->|success| H[dao.deleteAll\nClears the DB]
    G -->|failure| I[Events remain in DB\nRetry on next tick]
    I -.->|next tick| G
```
