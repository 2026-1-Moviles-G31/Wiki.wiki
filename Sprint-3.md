# Sprint 3 Deliverable

[_Ethics video link_](https://youtu.be/8YC0IPGxRNA)
# 1. List of implemented features (IF)
| # | Feature                                                                                                                                                  | Member                 | Programming Language / Framework   |
|:-:|----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|------------------------------------|
| 1 | Navigation Bar and routing (stack) allowing the user (student) to navigate different pages. Feature Usage tracking from GUI to back to analytics front.  | Miguel Reina           | Flutter / Dart - python - react/d3 |
| 2 | Authentication via Sign up and Login                                                                                                                     | Juan Esteban López     | Kotlin                             |
| 3 | Student's home screen, allowing the user (Student) to see different Tutors to choose from                                                                | Juan Esteban López     | Kotlin                             |
| 4 | Listing all of the tutors in the home page                                                                                                               | Jessica Garay          | Flutter                            |
| 5 | Context aware theme (Light-Dark mode) according to the settings of the device, or according to time                                                      | Juan David Perez       | Flutter                            |
| 6 | geolocalization system for cheaking tutors near by   | Daniel Roa | Kotlin                             |
| 7 | Edit the profile and upload photos with the camera   | Jessica Garay| Flutter    |                      
| 8 | Booking a session from the detailed tutor page | Juan David P | Flutter |
| 9 | Authentication via Sign up and Login                                                                                                                     | Jessica Garay   | Flutter                           |
| 10 | Implement tutor profile view | Daniel Roa | Kotlin | 
| 11 | Booking a session from the tutor page or home page| Daniel Roa | Kotlin |
| 12 | Search Caching Strategy | Daniel Roa | Kotlin |     
| 13 | Session list for upcoming and past | Kotlin |                                                      

---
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

## Flutter

### 1 strategy) Eventual Connectivity Strategy in Poor Connectivity during session booking (Juan David P)

As one of the eventual connectivity solution, the scenario "Poor connectivity during session booking" was implemented. This scenario happens when a student tries to book a tutoring session but the device has poor internet connection, no connection, or the database takes too long to respond.

Instead it failing completely or leaving an eternal loading screen, the app now saves the booking locally and synchronizes it automatically when the connection improves.

### Scenario Managed

**Poor or unavailable connectivity while creating a session booking.**

This can happen when:
* The user presses the Book Session button while offline.
* The device has unstable internet.
* Firestore does not respond quickly enough.
* The network request hangs.

In this scenario, the app will preserve the user's booking attempt and complete it later.

### Implemented solution

The booking process starts when the user presses the **Book session** button in the tutor detail page. That is when the app creates a Session object.

Before sending the session to the database, the app creates a unique _clientRequestId_. Its purpose is to make each booking attempt easily identifiable inside the device, before the database creates a document ID for it.

This is important because the app may retry the same booking later. Without this ID, the same pending booking could be uploaded more than once, creating duplicated sessions.

### Normal Connectivity Behavior

1. The user presses Book Session.
2. The app builds the Session object.
3. The app creates a clientRequestId.
4. The session is sent to the database.
5. The database creates the session successfully.
6. The app receives the database session ID.
7. The user sees a success message confirming that the session was booked.

In this case, the booking is completed immediately and nothing is saved locally as pending.

### Poor connectivity Behavior
The app first checks if a session with the same clientRequestId already exists in the database. Then, it tries to create the session normally. If either operation fails or takes too long, the app assumes that the booking cannot be completed immediately.

Instead of discarding the booking, the app saves the Session locally using SharedPreferences through a PendingBookingService.

In the poor connectivity case, the function used to createSessions returns null. The UI uses this result to show the user a message explaining that the booking was saved and will be synchronized later when the connection improves.

The button also uses a loading state with a try/finally block, so even if the network operation fails or times out, the button does not remain stuck loading forever.

### Local Pending Booking Storage
Pending bookings are managed by PendingBookingService.

This service:
* Saves locally the pending sessions.
* Reads the stored pending sessions.
* Removes a pending session after it has been uploaded successfully.

Pending sessions are saved using SharedPreferences.

### Automatic Synchronization

The function syncPendingBookings reads all locally saved pending bookings and tries to upload them to the database when the connection is available again.

### Connectivity detection

The function ConnectivitySyncService is started when the app launches. It uses the connectivity_plus package to checks if the devices has an internet connection and it listens for future changes in the connection.

It starts automatically the syncPendingBooking method when it detects the reconnection when there was a lost.

### How the App Behaves

The final behavior of the app is the following:

1. The user tries to book a session.
2. The app generates a clientRequestId.
3. The app tries to create the session in the database while using a timeout.
4. If the database succeeds, the session is booked immediately, and it shows a messages informing the user.
5. If the database fails or times out, the session is saved locally as pending.
6. The user sees a message saying the booking was saved and will be synchronized later.
7. When the device reconnects to the internet, the app automatically retries pending bookings.
8. Once a pending booking is uploaded successfully, it is removed from local storage.
9. The clientRequestId prevents duplicated sessions during retries. 

### Design Justification

This solution was chosen to improves the user experience during a poor connectivity scenario. In this way, the user does not lose the attempt of booking, does not need to repeat the action manually, and does not get stuck on a loading screen.

It keeps consistency using the clientRequestId to make the booking operation idempotent.

Overall, it follow an eventual connectivity strategy because the app allows the user action to be completed locally first and synchronized with the backend later when the network  becomes available again.



### 2 strategy) Strict Online Strategy (Jessica Garay)

As one of the connectivity strategies, the Strict Online Strategy was implemented for operations that require immediate consistency. This scenario occurs when a user performs critical actions that cannot be executed locally.

Instead of attempting to simulate the action offline or storing it locally, the app enforces real-time validation through network communication to guarantee correctness and security.

### Scenario managed

**Critical operations that require real-time validation and cannot be executed offline.**

This can happen when:
* The user tries to log in or sign up and credentials must be validated remotely.
* The user updates sensitive profile information.
* The user confirms a tutoring session that depends on real-time availability.
* The app needs to access remote services such as authentication or data storage.
* The device has no internet connection.
* The network is unstable or requests take too long to respond.

In this scenario, the app does not allow the action to proceed without a successful network response.

### Implemented solution

When the user triggers a critical action, the app immediately performs a network request.

The system relies entirely on the response from the network to confirm whether the action was successful.

### Normal connectivity behavior

1. The user enters their credentials and taps "Log In" or "Sign Up".
2. The app sends the authentication request to Firebase.
3 Firebase validates the credentials.
If the credentials are correct and the network is available:
 4. The backend returns a success response.
 5.The app grants access and navigates the user to the main screen.

The user can now use the app with their authenticated session.

### How the app behaves

When the user tries to log in or sign up, the app:

1. Checks for an active internet connection.
2. Sends the credentials to Firebase.
3. If the network responds successfully, the user is granted access and navigated to the main screen.
4. If there is no connection or the request fails, the action is blocked and a message is shown:
"No internet connection. Unable to log in."

### Design justification

This strategy was chosen for operations that require strong consistency and immediate validation.

Allowing offline execution in these cases could:

* Create conflicting states.
* Break security constraints.
* Cause data inconsistencies between client and remote services.

By enforcing strict online execution, the system guarantees that all critical operations are valid and consistent.

### 3 strategy) Cache First, Then Network (Miguel)

As one of the connectivity strategies, the Cache First, Then Network Strategy was implemented for data that should be quickly available to the user while still being updated when possible.

Instead of waiting for a network response, the app prioritizes showing locally stored data and then refreshes it in the background when connectivity is available.

### Scenario Managed

Data that is useful offline but should be updated when possible.

This can happen when:
* The user opens a screen that displays previously fetched data.
* The device has slow or unstable internet.
* The device is temporarily offline.
* The user revisits a section that was already loaded before.

In this scenario, the app prioritizes immediate data display while ensuring it can be updated later.

### Implemented solution

When the app needs to retrieve data, it first checks the local cache and returns it immediately if available.

After that, the app attempts to fetch updated data through the network in the background.

If new data is received, the cache is updated without interrupting the user experience.

### Normal connectivity behavior

1. User requests subject data.
2. App waits for a network response.
3, Data is displayed once it’s received from the server.
4, If the network is slow or unavailable, the user waits or sees an error.

### How the app behaves

The final behavior of the app is the following:

1. User requests subject data.
2. App instantly displays cached subject data.
3.App fetches updated data from the network in the background.
4. If new data arrives, the UI updates and the cache is refreshed.
5.If the update fails, the user continues to see the cached data without interruption.

### Design Justification

This strategy was chosen to improve user experience.

It allows:
* Instant data access without waiting for the network.
* Continued usability in offline scenarios.
* Gradual data improvement when connectivity is restored.

It is especially effective for data that does not change frequently.

### 4. Network First, Fallback to Cache (Jessica Garay)

As one of the connectivity strategies, the Network First, Fallback to Cache Strategy was implemented for data that should be as up-to-date as possible, while still remaining accessible when connectivity is limited or unavailable.

Instead of prioritizing speed, this strategy prioritizes freshness, only relying on cached data when the network request cannot be completed.

### Scenario Managed

Data that should be as fresh as possible, but still usable offline.

This can happen when:
* The user opens a screen where updated information is important.
* The device has unstable internet.
* The network request fails or times out.
* The user temporarily loses connection while navigating the app.


### Implemented solution

When data is requested, the app first attempts to retrieve it through the network.

If the request succeeds, the data is returned and stored in cache for future use.

If the request fails, the app falls back to the locally cached data.

### Normal Connectivity Behavior

1.User requests the tutor list.
2. App waits for a network response.
3. Latest tutor data is displayed if the network is available.
4. If the network is unavailable, the user sees an error or no data.
In this case, the user always sees fresh and updated data.


### How the App Behaves

The final behavior of the app is the following:

1. User requests the tutor list.
2. App tries to fetch the latest data from the network.
3. If the network request succeeds, fresh tutor data is shown and cached.
4. If the network request fails, cached tutor data is displayed instead.
5. The user can always see tutor information, even with poor or no internet.

### Design Justification

This strategy was chosen to maintain data freshness as a priority, while still ensuring the app remains functional in offline scenarios.

It allows:
* Access to the most recent data whenever possible.
* Graceful degradation when connectivity is poor.
* Continuity of user experience without breaking the app.

It is especially useful for data that changes frequently and benefits from being up-to-date, such as lists of tutors or sessions.

---
# 3. Business Questions Implemented

|        Member       |                              BQ implemented                              | Answer Location | Subgroup |
|:--------------------|:-------------------------------------------------------------------------|:----------------|:---------|
| Miguel Arturo Reina | Which days and time slots show the highest tutoring session demand? (T5) | Analytics Front | Flutter  |
| Juan David Perez    | What percentage of booking attempts are completed immediately versus saved as pending due to poor connectivity? (T1?) | Analytics Front | Flutter |
| Juan Esteban Lopez  | What functionalities spent our clients the most time in the last month?   | Analytics Front | Kotlin   |
| Jessica Sofia Garay Acosta | Which tutoring-subject has increased the most in demand in the last week? (T5) | Analytics Front | Flutter |
| Daniel Roa Uribe       | Which tutors with high booking conversion can be recommended to external partners for marketing or recruitment purposes? (T4)  | Analytics Front | Kotlin   |

---
# 4. Multithreading strategies

## Flutter - Analytics Isolate (Miguel Reina y Jessica)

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

## Flutter - Light/Dark theme (Juan David P)

To improve the user experience using the app, the themes were introduced storing the user preferences on which mode to use in the device using caching (sharedPreference). This allows the app to immediately restore the selected theme when it opens, without requiring network request or recomputing the setting from an external source. This works as a cache of the UI state, improving responsiveness and user experience.

## Kotlin - Explore Search Caching strategy (Daniel Roa)

To improve user experience and reduce unnecessary recomputation in the Explore screen, 
a local caching strategy was implemented for search queries and their results. 
This strategy persists recent searches and reuses previous results when possible, 
minimizing processing and providing faster response times.

### Storage and persistence
The cache is implemented using `SharedPreferences`, not a database. Data is serialized as JSON 
and survives across app sessions.

Stored data:
- `recentSearches`: list of recent queries
- `cachedResults`: mapping of query → cached tutor IDs + dataset signature

### Cache structure and policy
The caching strategy follows an LRU (Least Recently Used) approach limited to 5 entries.

- Cache key: normalized query (`trim() + lowercase()`)
- If a query already exists, it is moved to the front
- If a sixth query is added, the oldest one is evicted
- No semantic duplicates (case/spacing differences are normalized)

### What is cached
Instead of storing full Tutor objects, the cache stores:
- List of `tutorIds` returned by the query
- A `datasetSignature` representing the state of the tutor dataset at the time of the search

This reduces storage size and avoids stale object duplication.

### Cache invalidation
Cached results are only reused if:
- The query matches
- The current dataset signature matches the stored one

If the tutor dataset changes (e.g., name, subjects, rating, reviews), 
the cache is invalidated and recomputed automatically.

### Execution flow

```mermaid
flowchart TD
    A[User types query] --> B[Debounce 250ms]
    B --> C{Query not empty?}
    C -->|No| D[Show recent searches UI]
    C -->|Yes| E[Normalize query]
    E --> F[Check cache]
    F -->|Valid cache hit| G[Reuse cached tutorIds]
    F -->|Cache miss or invalid| H[Compute results]
    H --> I[Update cache]
    G --> J[Apply subject filter]
    I --> J
    J --> K[Render results]