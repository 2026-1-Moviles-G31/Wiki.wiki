# Sprint 3 Deliverable

# 2. Eventual Connectivity Strategies

## Kotlin

### Cache then Network Strategy (Juan Esteban)
- **Real-time Network Monitoring:** We implemented a NetworkMonitor.kt that utilizes ConnectivityManager to emit a continuous Flow<Boolean> of the connection status. This allows the app to react instantly and concurrently to connectivity changes without blocking data loads.
- **Informative UI Feedback:** To mitigate **Anti-pattern #3 (Non-informative message)** and avoid stuck progress bars, we implemented a reactive Smart Banner on the Sessions screen:
    - **Offline State:** When the connection is lost, a non-intrusive banner appears, informing the user that the app is in "Offline Mode" and is safely displaying cached data from the local database.
    - **Reconnection State:** When internet access returns, a temporary green banner ("Back online") provides positive reinforcement that the app is synchronizing.
- **Resiliency (Single Source of Truth):** The UI layer never reads directly from the network. It exclusively observes the Room Database via a reactive Kotlin Flow. This ensures 100% data availability even when offline.

```mermaid
flowchart TD
    A[NetworkMonitor] -- Connectivity Flow --> B{Is Online?}
    B -- No --> C[Display Gray Banner: Offline Mode]
    B -- Yes --> D[Display Green Banner: Back Online]
    E[SessionsViewModel] -- collect() --> F[(Room DB: Single Source of Truth)]
    F -- Flow Emission --> G[UI: Sessions List]
    D -- Background Sync --> H[Fetch from Firebase Firestore]
    H -- Success / Duplication --> F
```

---
# 3. Business Questions Implemented

|        Member       |                              BQ implemented                              | Answer Location | Subgroup |
|:--------------------|:-------------------------------------------------------------------------|:----------------|:---------|
| Miguel Arturo Reina | Which days and time slots show the highest tutoring session demand? (T5) | Analytics Front | Flutter  |
|  Juan David Perez  |  What percentage of booking attempts are completed immediately versus saved as pending due to poor connectivity? (T1?) | Analytics Front | Flutter |
|Juan Esteban Lopez   |What functionalities spent our clients the most time in the last month?   | Analytics Front | Kotlin   |
| Jessica Sofia Garay Acosta| Which tutoring-subject has increased the most in demand in the last week? (T5)| Analytics Front |   Flutter  |                                                                    

---
# 4. Multithreading strategies

## Flutter - Analytics Isolate (Miguel Reina)

The analytics feature runs on a dedicated Dart isolate separate from the main UI thread. The main isolate spawns the analytics isolate at startup and communicates with it exclusively through message passing via SendPort and ReceivePort. This ensures that event queuing, SQLite persistence, and Firebase flushing never block the UI. The two isolates share no memory — the only data crossing the boundary are UsageEvent objects sent as messages.

```mermaid
flowchart TD
    subgraph MAIN["Main Isolate — UI Thread"]
        A[Firebase.initializeApp] --> B[FeatureUsageDAO.init\nWarms up SQLite]
        B --> C[Isolate.spawn\nSpawns analytics isolate]
        C --> D[UsageAnalyticsService\nSends UsageEvent messages]
        D --> E[Flutter UI\nNever blocked]
    end

    subgraph ANALYTICS["Analytics Isolate — Background Thread"]
        F[BinaryMessenger.init\nEnables platform channels] --> G[AnalyticsIsolateWorker\nstart + timer]
        G --> H[handleEvent\nQueue + SQLite insert]
        H --> I[_flushQueue\nWrites batch to Firebase]
        I --> J[ReceivePort.listen\nHandles incoming messages]
    end

    C -->|spawn| F
    F -.->|SendPort| B
    D -->|UsageEvent| J
    D -.->|dispose| J
    I --> K[(Firebase Firestore)]
```
## Kotlin

### Coroutines and Structured Concurrency (Juan Esteban)
To avoid the **GUI lagging anti-pattern** and ensure a responsive experience, we utilized Kotlin Coroutines to offload intensive tasks and manage concurrency:

- **Dispatchers.IO:** For the SessionManager.kt (SharedPreferences), we explicitly launch coroutines using Dispatchers.IO (during the login success callback). This ensures that disk read/write operations are performed on a dedicated thread pool optimized for I/O, preventing any blocking of the main thread and avoiding Application Not Responding errors.
- **Room:** By defining database operations as suspend functions and returning Flow in our SessionDao, we leverage Room's native Main-Safe design. Room automatically executes these database transactions on its own background I/O dispatcher.
- **Lifecycle-Aware Execution:** All coroutines are launched within the viewModelScope. This guarantees that background tasks (such as network monitoring or data fetching) are automatically canceled when the ViewModel is cleared, preventing memory leaks. State updates to the UI safely default to the Main thread.
```mermaid
flowchart TD
    subgraph MAIN["Main Thread (UI)"]
        A[SessionsViewModel] --> B[viewModelScope.launch]
        B --> C[Update UI StateFlow]
        C --> D[SessionsScreen updates]
    end

    subgraph BACKGROUND["Background Threads (I/O)"]
        E[NetworkMonitor Flow]
        F[Room DAO suspend / Flow]
        G[SessionManager SharedPreferences]
    end

    B -.->|Dispatchers.IO| G
    B -.->|Main-Safe| F
    E -.->|Emits Boolean| B
```


# 5. Local storage

## Flutter - Local storage of UserEvents via sqflite (Miguel Reina)
The local storage layer uses SQLite via sqflite as a durable offline cache for analytics events. Every event is written to the local database the moment it is captured, ensuring no data is lost between sessions or during network failures. On app startup, any events that were never flushed to Firebase are recovered from the database and reloaded into the in-memory queue. Once a batch is successfully written to Firebase, the database is wiped clean via deleteAll(), keeping the local storage lightweight.

```mermaid
flowchart TD
    A([App startup]) --> B[(SQLite DB)]
    B -->|load unsynced events| C[In-memory queue]
    D[New event] -->|dao.insert| B
    D --> C
    C -->|timer tick| E{Flush to Firebase}
    E -->|success| F[dao.deleteAll]
    E -->|failure| C
```

## Kotlin

### 1. Session Management (Juan Esteban)
For user authentication state we utilize Android's SharedPreferences framework. We created this files:
- SessionManager.kt: The core utility class handling the shared preferences logic.
- StorageModule.kt: Instructs Hilt on how to provide the SessionManager as a Singleton across the app.

**Purpose:** The primary goal of this component is to persist the user's active session state ( is_logged_in boolean and the user_id string). This allows the application to "remember" the user across app restarts, bypassing the login screen on subsequent launches.

**Privacy & Security:** The storage is initialized using Context.MODE_PRIVATE. This OS-level security constraint guarantees that the XML file containing these preferences is completely private. No other applications on the device can read or write to this file, protecting the user's unique identifier.

### 2. Room Database for sessions (Juan Esteban)

We implemented a local SQLite database using the **Room Persistence Library** for sessions and we created this files:

- SessionEntity.kt: The data class defining the SQLite table schema.
- SessionDao.kt: The Data Access Object containing the SQL queries and operations.
- AppDatabase.kt: The abstract class extending RoomDatabase that ties the entities and DAOs together.

**Purpose:** So we can provide offline mode by storing a local copy of the user's tutoring sessions, the student can view their upcoming schedule and session history even when they are in a subway, basement, or any area with zero cellular connectivity.

**The Entity (SessionEntity):** This file maps our Kotlin data objects directly into an SQLite table. It defines the primary keys, column names, and data types, ensuring type safety when saving complex session details (tutor name, dates, topics, and status).

# 7. Caching strategies

## Flutter - Usage Analytics Caching strategy (Miguel Reina)

To ensure no user events are lost between sessions or network failures, `AnalyticsIsolateWorker` 
implements a three-layer caching strategy backed by SQLite. Events are durably persisted locally 
as soon as they are captured, held in memory for efficient batching, and periodically flushed to 
the backend with automatic retry on failure.

### Layer 1 - Immediate persistence
Every time a new event is received, it is instantly written to SQLite via `dao.insert()`. 
This guarantees that no event is lost if the app is unexpectedly closed or crashes before the next flush.

### Layer 2 - In-memory queue
`_eventQueue` acts as a RAM mirror of the persisted events. It tracks what needs to be sent 
on the next flush without requiring a DB read on every tick, keeping the flush logic fast and lightweight.

### Layer 3 - Periodic flush with rollback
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
