# 1. Ethics video 

[_Ethics video link_](https://youtu.be/zvO4ldyyZ_E?si=xM5WzK_sjKiaC7qY)

# 2. Value proposition and justification

### **Value Proposition**

Our app connects students with tutors in a fast, safe, and informed way. Unlike generic messaging platforms or informal word-of-mouth referrals, we offer a dedicated space where students can discover tutors, view their profiles, book sessions, and rate their experience, all from their phones. The core value we deliver is reducing friction in the tutor-finding process while building trust through transparency and accountability.


### **Justification**

The implemented features directly support this proposition. Login and signup with session persistence (via SharedPreferences and a local Room database) ensure users stay connected and have a smooth experience from the first open. The tutor search and tutor profile views address the student's core need: finding the right person quickly with enough information to decide. The session booking flow closes the loop from discovery to commitment. The offline banner and network monitor show a commitment to reliability even in poor connectivity conditions, which matters in real student environments. Feature tracking and crash analytics (sent to Firestore) allow the team to understand usage patterns and prioritize improvements based on real data, which supports our data-driven approach. The tutor conversion rate business question ties directly to revenue viability: if students who view a tutor profile actually book a session, the platform sustains itself. A freemium or commission-based revenue model, where the platform takes a percentage of paid sessions or charges tutors a subscription for visibility, is supported by this funnel data.

### **Screenshots**

#### Flutter app
<img width="400" alt="image" src="https://github.com/user-attachments/assets/1a36dc28-dd2f-4542-9f83-8053047a8da6" />

<img width="400" alt="image" src="https://github.com/user-attachments/assets/455a9104-6fb6-4c25-b757-5a7c568050f7" />


#### Analytics Dashboard
<img width="1837" alt="image" src="https://github.com/user-attachments/assets/cddf41b3-e411-4af5-adb9-53945033d6bc" />

<img width="1837" alt="image" src="https://github.com/user-attachments/assets/2e684d80-b0ee-4264-a502-bad560b0615e" />

#### Kotlin app

<img src="https://github.com/user-attachments/assets/b3459541-f6a4-476c-9958-31ecb9731d40" width="400"/>

<img src="https://github.com/user-attachments/assets/f65e8dc4-3899-41a0-b401-95c7924c398e" width="400"/>

---
# 3. Implemented micro-optimizations

Here is a summary of the implemented micro-optimizations made for this Sprint
| Microptimization strategy | Repository / App | Feature involved | Team Member |
|---|---|---|---|
| Usage of `const` constructors as much as possible | Flutter | NavigationBar for student and tutor menu | Miguel Reina, Juan David, Jessica |
| Usage of `wait` to load the upcoming and history sessions non-sequentially | Flutter | Sessions page and both of its tabs | Miguel Reina, Juan David , Jessica|
| Implementation of a 300ms debouncer for the typing search bar | Flutter | Home page and its search | Miguel Reina, Juan David , Jessica |
| Usage of onChangedEnd for the price range bar | Flutter | Home page and it price range | Miguel Reina, Juan David, Jessica |
| Usage of unique key parameters in LazyColumn to prevent redundant UI recompositions | Kotlin | Reviews Hub | Juan Esteban |
| Search optimization using indexed loops, preallocated HashMap, and normalized query caching to reduce intermediate collections, GC pressure, and CPU overhead  | Kotlin | Tutor search and filtering (ExploreViewModel) | Daniel | 



## 3.1. Usage of `const` constructors as much as possible (by Miguel, Juan David, Jessica)

The official [Flutter documentation](https://docs.flutter.dev/perf/best-practices) recommends marking constant objects with const wherever possible. This tells the Flutter engine to skip re-rendering widgets that haven't changed, reducing work on the main thread and keeping the UI smooth

<img width="1436" height="auto" alt="image" src="https://github.com/user-attachments/assets/a57ba38e-532a-47f4-a36f-5f93283bf519" />

Thus, we made changes primarily to the navigation bars the app (student navigation bar and tutor navigation bar) since they are one of the UI elements that change the most in our app. 


#### Code Before
<img width="437" height="769" alt="image" src="https://github.com/user-attachments/assets/0865b056-d6a4-4853-a49c-c8f31b189721" />

Notice there is a peak latency due to the build method, each time the user presses a different tab:

<img width="1914" height="auto" alt="image" src="https://github.com/user-attachments/assets/7a1ef641-0a54-4f00-8be3-22439fa4faa0" />


#### Code Now

<img width="642" alt="image" src="https://github.com/user-attachments/assets/914cfb2c-0da5-4e7f-ab85-81c224a7897d" />


<img width="1911" height="auto" alt="image" src="https://github.com/user-attachments/assets/5b5148c0-4f27-487a-9d12-2055c38cdb38" />

Notice now, there is only one high latency peak (because of the GUI specific page creation) but the other peaks of high latency are gone. 

## 3.2. Usage of `wait` to load the upcoming and history sessions non-sequentially (by Miguel, Juan David, Jessica)
[Video for subsections 2.2. - 2.3. - 2.4.](https://youtu.be/dSx85fVS4ac?si=5c0rLBVbiVvoi8BC)

Initially the application was loading sequentially the upcoming sessions and then the history sessions, causing a little delay since history had to wait for upcoming to load:

<img width="572" alt="image" src="https://github.com/user-attachments/assets/f71c37a3-0260-4e51-b82a-f565ef80da79" />

To micro-optimize this, it was decided that it would be better to load both of the concurrently using `wait` as shown in the following snippet:

<img width="545" alt="image" src="https://github.com/user-attachments/assets/9ed67c73-fb9b-4cc2-aa5c-1d27076de5b0" />

So now the app would fetch both of them at the same time reducing delay.

## 3.3. Implementation of a 300ms debouncer for the typing search bar
[Video for subsections 2.2. - 2.3. - 2.4.](https://youtu.be/dSx85fVS4ac?si=5c0rLBVbiVvoi8BC)

When the searching bar was used, the application would to start to look for what was being typed right away:

<img width="646" alt="image" src="https://github.com/user-attachments/assets/7425c589-a02d-4d14-88de-2c3c1d6a4fa3" />

This could affect the performance in a bad way since it would try to search as soon as something is typed, even when there is typos or there is a fast typing; overlapping several searches. To avoid this, it was decided a debunker had to be implemented so the searches would delay 300ms on every typed letter allowing the user to finish typing what it is searching for or correct typos. This was implemented in the following way:

1. A Timer was declared at the start of the class (and also its disposition).

<img width="545" alt="image" src="https://github.com/user-attachments/assets/c69ac104-d5e8-4add-9af0-2e733b9b96b8" />

2. A timer cancel every time a letter is typed, and restart its 300ms. Once it is done, the query proceeds.

<img width="674" alt="image" src="https://github.com/user-attachments/assets/feda1e5b-3ee0-40e7-94ff-914c8fca3744" />

This reduces the cpu used on every query since it will not be searching after every letter is typed, but it will wait for a bit.

## 3.4. Usage of onChangedEnd for the price range bar
[Video for subsections 2.2. - 2.3. - 2.4.](https://youtu.be/dSx85fVS4ac?si=5c0rLBVbiVvoi8BC)

Initially, when the price range bar was used, it would start to filter after every single pixel of movement, since it was acting onChange:

<img width="633" alt="image" src="https://github.com/user-attachments/assets/9dd86593-1541-40a7-82cb-55efde5e6394" />

But with this micro-optimization, the price range bar will wait until the onChangeEnd to start the query:

<img width="657" alt="image" src="https://github.com/user-attachments/assets/6ad516a6-3146-4f0b-8449-4e5b0fbe612e" />

This improve the performance in the same way as subsection 2.3. because it would make the query to wait for a bit before it starts, stopping unnecessary queries.

## 3.5 Usage of unique key parameters in LazyColumn to prevent redundant UI recompositions (by Miguel, Juan David, Jessica)

Following the official [Jetpack Compose Performance Best Practices](https://developer.android.com/develop/ui/compose/performance/bestpractices), we implemented a proactive UI micro-optimization for our newly created dynamic lists.

As stated in the Android documentation, when rendering dynamic lists using a LazyColumn without an explicit key, the runtime defaults to tracking items by their positional index. If an item changes its state, or if new data streams in (e.g., when the real-time Firestore listener pushes a new student review to the UI), Compose is forced to unnecessarily recompose the entire list.

<img width="1097" alt="image" src="https://github.com/user-attachments/assets/85ec5610-ca60-4e64-8017-38864ed4bafe" />

To optimize the newly implemented Tutor Reviews Hub (WriteReviewScreen) and prevent future rendering bottlenecks when scrolling through extensive feedback logs, we explicitly assigned the document's unique Firestore ID as the key parameter in the items block. This guarantees stable structural identity. By doing this, the Compose runtime can track the exact instance of each review card, bypassing the composition phase entirely for rows whose data hasn't changed.

<img width="668" alt="image" src="https://github.com/user-attachments/assets/70c9d5f2-1b96-4139-b366-4c13a2098f25" />

## 3.6 Search Tutor optimization using indexed loops and HashMap counting (by Daniel)

The Search Tutor feature in the Kotlin app was micro-optimized in `ExploreViewModel.kt`.

Initially, the `featuredSubjects` list was recalculated directly inside the `uiState` construction using several chained Kotlin collection operations, including `flatMap`, `groupingBy`, `eachCount`, `entries`, `sortedWith`, `map`, and `take`.

Although the previous implementation was concise and functionally correct, it created multiple intermediate collections every time the Explore UI state was recomputed. This is relevant because the Explore/Search Tutor screen can be recalculated frequently when the tutor list changes or when the user interacts with the search and filtering flow.

### Before the micro-optimization

Before the change, `featuredSubjects` was built directly from the tutor list using chained collection operations:

```kotlin
val featuredSubjects = inputs.tutors
    .flatMap { it.subjects }
    .groupingBy { it.trim() }
    .eachCount()
    .entries
    .sortedWith(
        compareByDescending<Map.Entry<String, Int>> { it.value }
            .thenBy { it.key.lowercase() }
    )
    .map { it.key }
    .take(8)
```

This approach created temporary collections during each recomputation of `uiState`.

#### Implemented micro-optimization

To reduce allocation pressure, the logic was extracted to a helper function called `buildFeaturedSubjects()`. The `uiState` construction now calls the helper function instead of chaining several collection operations inline.

```kotlin
val featuredSubjects = buildFeaturedSubjects(inputs.tutors)
```

The new helper function counts subject occurrences directly using indexed loops and a `HashMap`:

```kotlin
private fun buildFeaturedSubjects(tutors: List<Tutor>): List<String> {
    val subjectCounts = HashMap<String, Int>(16)

    for (tutorIndex in tutors.indices) {
        val subjects = tutors[tutorIndex].subjects

        for (subjectIndex in subjects.indices) {
            val subject = subjects[subjectIndex].trim()
            subjectCounts[subject] = (subjectCounts[subject] ?: 0) + 1
        }
    }

    return subjectCounts.entries
        .sortedWith(
            compareByDescending<Map.Entry<String, Int>> { it.value }
                .thenBy { it.key.lowercase(Locale.ROOT) }
        )
        .take(8)
        .map { it.key }
}
```

This keeps the same behavior as before: the app still shows the most frequent featured subjects, sorted by frequency and then alphabetically when there is a tie. The difference is that the counting phase now avoids unnecessary intermediate collections.

### Why this is a micro-optimization

This is a micro-optimization because the functional output remains the same, but the internal implementation reduces memory work in a frequently recalculated path.

The optimization focuses on:

1. Avoiding intermediate collections created by `flatMap`, `groupingBy`, and `eachCount`.
2. Counting subjects in a single explicit pass through the tutor list.
3. Using a `HashMap` to store subject frequencies directly.
4. Keeping sorting and limiting only for the final result.

This reduces memory pressure in the Search Tutor / Explore flow, especially when `uiState` is recalculated multiple times.

### Profiling methodology

The optimization was evaluated with Android Studio Profiler using the following task:

- `Track Memory Consumption (Java/Kotlin Allocations)`

The tested scenario was:

1. Open the Kotlin app.
2. Navigate to the Explore/Search Tutor flow.
3. Interact with the search bar and tutor filtering flow.
4. Record Java/Kotlin allocations before the optimization.
5. Apply the micro-optimization in `ExploreViewModel.kt`.
6. Repeat the profiling process after the optimization.

#### Profiler result before optimization

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/4c21c3ca-c87a-49ae-8ae8-f6c5dc77515a" />

Observed values before the optimization:

| Metric | Value |
|---|---:|
| App heap allocations | 633,838 |
| App heap deallocations | 52,178 |
| App heap total count | 581,660 |
| App heap shallow size | 24,259,490 bytes |
| Total memory visible in profiler | 312.3 MB |

### Profiler result after optimization

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/faede78f-b92f-4824-82f7-d36f5491fa6f" />

Observed values after the optimization:

| Metric | Value |
|---|---:|
| App heap allocations | 690,636 |
| App heap deallocations | 42,452 |
| App heap total count | 648,184 |
| App heap shallow size | 26,584,907 bytes |
| Total memory visible in profiler | 305.8 MB |


### Result interpretation

The second profiling run included more search interactions than the first one. Because of that, the absolute allocation count is not a strict one-to-one comparison. The after-optimization run was a heavier scenario because the app was faster, so higher accumulated allocations are expected.

Even with more searches in the second run, the total memory visible in the profiler stayed stable and slightly lower than the first run (`312.3 MB` before vs. `305.8 MB` after). Additionally, the memory usage was much more stable, and there were fewer GC events, indicating reduced garbage collection activity.

The most important part of the micro-optimization is the code-level change: `featuredSubjects` is no longer built with multiple chained collection operations on each recomputation. Instead, the app now counts subjects using indexed loops and a `HashMap`, reducing unnecessary intermediate collection creation in the recalculation path.


---
# 4. List of implemented features (IF)

| # | Feature | Member | Programming Language / Framework |
|:-:|---------|--------|----------------------------------|
| 1 | Concurrent workers to sync pending sessions when the app is back online | Juan David Perez | Flutter |
| 2 | Booking a session at a specific date and time after fetching availability slots | Juan David Perez | Flutter |
| 3 | Offline-first Tutor Reviews Hub with eventual connectivity sync | Juan Esteban Lopez | Kotlin |
| 4 | Session Lifecycle Management | Juan Esteban Lopez | Kotlin |
| 5 | Availability slots choosing for tutors | Miguel Reina | Flutter |
| 6 | History sessions for tutors | Miguel Reina | Flutter |
| 7 | Session Booking with eventual connectivity sync | Daniel Roa Uribe | Kotlin |
| 8 | Tutor statistics dashboard showing tutor performance and earnings | Jessica Garay | Flutter |
| 9 | Functionality to create and edit tutor reviews | Jessica Garay | Flutter |
                                                          

---
# 5. GUI views implemented
| # |                 Feature                | Member       | Programming Language |
|:-:|:--------------------------------------:|--------------|----------------------|
| 1 | 'Book session' student view | Juan David Pérez | Flutter |
| 2 | 'Write Review' Dialog | Juan Esteban Lopez  | Kotlin  |
| 3 | Tutor Reviews Hub | Juan Esteban Lopez  | Kotlin  |
| 4 | Availability slot in tutor view | Miguel Reina | Flutter |
| 5 | Sessions in tutor view | Miguel Reina | Flutter |
| 6 | History in sessions view | Daniel Roa | Kotlin |
| 7 | Tutor Home view | Jessica Garay | Flutter |
| 8 | Review Management view | Jessica Garay | Flutter |
| 9 | Tutor Review Form view | Jessica Garay | Flutter |
| 10 | Tutor Statistics view | Jessica Garay | Flutter |

---
# 6. Business Questions implemented
| # | Member | BQ implemented | Answer Location | Subgroup |
|:-:|--------|----------------|-----------------| -------- |
| 1 | Juan David Perez | Which subjects show the highest tutoring demand and could become opportunities for academic partnerships? | Analytics Front | Flutter |
| 2 | Miguel Arturo Reina  |  What is the average revenue generated per tutor in the last month? | Analytics Front  |  Flutter |
| 3 | Daniel Roa Uribe  | How many days without attending a session | Home Page | Kotlin |                                                      
| 4 | Jessica Garay | How many new users joined the platform in the last month? | Analytics Front | Flutter |

---
# 7 Functionalities and design details 

To successfully acomplish this item from the deliverable, some additional sections are presented so that the content is complete. The other sections can be found before this one. 

## 7.1 Complete list of functionalities

| Functionality | Sprint | Member |
|---|---|---|
| **[Kotlin] User Login** | Sprint 2 | Juaneslot01 (Juan Esteban) |
| **[Kotlin] User Sign Up** | Sprint 2 | Juaneslot01 (Juan Esteban) |
| **[Kotlin] User profile view with location** | Sprint 2 | DanielRoaUribe (Daniel Roa Uribe) |
| **[Flutter] Bottom navigation bar** | Sprint 2 | mreinaroca (Miguel) |
| **[Flutter] Feature and tab interaction tracking** | Sprint 2 | mreinaroca (Miguel) |
| **[Flutter] List of tutors component** | Sprint 2 | Jssoff (Jessica) |
| **[Flutter] Edit profile and upload photos with camera** | Sprint 2 | Jssoff (Jessica) |
| **[Flutter] Context-aware Light/Dark mode theme** | Sprint 2 | iamdavidpd (Juan David Pérez) |
| **[Flutter] Biometric login (fingerprint/face)** | Sprint 2 | iamdavidpd (Juan David Pérez) |
| **[Flutter] Analytics back-end connection** | Sprint 2 | mreinaroca (Miguel) |
| **[Kotlin] Backend integration** | Sprint 3 | Juaneslot01 (Juan Esteban) |
| **[Kotlin] User session persistence (SharedPreferences)** | Sprint 3 | Juaneslot01 (Juan Esteban) |
| **[Kotlin] Session booking flow** | Sprint 3 | Juaneslot01 (Juan Esteban) |
| **[Kotlin] Network connectivity monitor** | Sprint 3 | DanielRoaUribe (Daniel Roa Uribe) |
| **[Kotlin] Offline banner (UX)** | Sprint 3 | DanielRoaUribe (Daniel Roa Uribe) |
| **[Flutter] Authentication via Sign Up and Login** | Sprint 3 | Jssoff (Jessica) |
| **[Flutter] Local storage for tutor listing, filtering, and authentication features** | Sprint 3 | Jssoff (Jessica) |
| **[Flutter] Multithreading for tutor-related functionalities** | Sprint 3 | Jssoff (Jessica) |
| **[Flutter] Eventual connectivity sync strategies for tutor and authentication flows** | Sprint 3 | Jssoff (Jessica) |
| **[Flutter] Local database for usage tracking (replaces SharedPreferences)** | Sprint 3 | mreinaroca (Miguel) |
| **[Flutter] Multithreading (worker isolate) for UsageAnalyticsTracking** | Sprint 3 | mreinaroca (Miguel) |
| **[Flutter] Offline-First Session Booking (eventual connectivity sync)** | Sprint 3 | iamdavidpd (Juan David Pérez) |
| **[Flutter] Concurrent workers to sync pending sessions when back online** | Sprint 4 | iamdavidpd (Juan David Pérez) |
| **[Flutter] Session booking at a specific date and time with availability slots** | Sprint 4 | iamdavidpd (Juan David Pérez) |
| **[Kotlin] Offline-First Tutor Reviews Hub with eventual connectivity sync** | Sprint 4 | Juaneslot01 (Juan Esteban) |
| **[Kotlin] Session Lifecycle Management** | Sprint 4 | Juaneslot01 (Juan Esteban) |
| **[Flutter] Availability slots selection for tutors** | Sprint 4 | mreinaroca (Miguel Reina) |
| **[Flutter] Tutor session history view** | Sprint 4 | mreinaroca (Miguel Reina) |
| **[Kotlin] Session booking with eventual connectivity sync** | Sprint 4 | DanielRoaUribe (Daniel Roa Uribe) |
| **[Flutter] Tutor Home View** | Sprint 4 | Jssoff (Jessica) |
| **[Flutter] Tutor Statistics Dashboard** | Sprint 4 | Jssoff (Jessica) |
| **[Flutter] Tutor Review Management View** | Sprint 4 | Jssoff (Jessica) |
| **[Flutter] Tutor Review Form** | Sprint 4 | Jssoff (Jessica) |
| **[Flutter] Create and Edit Tutor Reviews** | Sprint 4 | Jssoff (Jessica) |


## 7.2 Complete list of BQ

> There are few BQ since some members at some sprints did not developed a BQ for that sprint. 

| BQ | BQ Type | Sprint | Member |
|---|---|---|---|
| **Where are the top 5 code locations where the app fails?** | Type 1 | Sprint 2 | Juaneslot01 (Juan Esteban) |
| **What are the most used features in our app in a given period time?** | Type 3 | Sprint 2 | mreinaroca (Miguel Reina) |
| **What percentage of booking attempts are completed immediately vs saved as pending due to poor connectivity?** | Type 2 | Sprint 3 | iamdavidpd (Juan David Pérez) |
| **Which days and time slots show the highest tutoring session demand?** | Type 5 | Sprint 3 | mreinaroca (Miguel Reina) |
| **Which tutoring-subject has increased the most in demand in the last week?** | Type 5 | Sprint 3 | Jssoff (Jessica) |
| **Which subjects show the highest tutoring demand and could become opportunities for academic partnerships?** | Type 2 | Sprint 4 | iamdavidpd (Juan David Pérez) |
| **What is the average revenue generated per tutor in the last month?** | Type 4 | Sprint 4 | mreinaroca (Miguel Reina) |
| **How many days has a student gone without attending a session?** | Type 1 | Sprint 4 | DanielRoaUribe (Daniel Roa Uribe) |
| **How many new users joined the platform in the last month?** | Type 4 | Sprint 4 | Jssoff (Jessica) |


## 7.3 Eventual connectivity strategies

### Kotlin

#### Offline Reviews Sync (Juan Esteban)

To handle poor or non-existent network conditions when a student submits a review, the app implements a reactive eventual connectivity strategy.

1. Network Monitoring: A NetworkMonitor constantly observes the device's connectivity status through a Kotlin StateFlow.
2. Action Interception: When a review is submitted, the ReviewRepositoryImpl checks the current network state. If offline, the request is intercepted and redirected to the local database instead of failing.
3. Automatic Recovery: As soon as the NetworkMonitor detects that the device is back online, it triggers syncPendingReviews(). This function reads all pending operations from the local storage, pushes them to Firestore, and safely deletes the local copies only after a successful upload.
  
#### Offline Tutor Booking Sync (Daniel Roa) 

To support unreliable or unavailable network conditions during tutor session booking, the app implements an eventual connectivity strategy focused on preserving user actions and synchronizing them automatically when possible.

Network Monitoring: A `NetworkMonitor` continuously observes connectivity changes through a Kotlin `Flow`, allowing the app to react as soon as the device goes offline or comes back online.  

Action Interception: When a student attempts to book a tutor session, the `SessionRepositoryImpl` first evaluates the current network state. If the device is online, it tries to perform the remote booking immediately. If the device is offline, or the request fails due to temporary network issues such as connection loss or timeout, the booking is not discarded. Instead, it is stored locally as a pending operation.  

Automatic Recovery: Once the `NetworkMonitor` detects that connectivity has been restored, the repository automatically triggers the synchronization process for all pending booking requests. Each pending operation is retried against Firestore. If the booking succeeds, its status is updated to `CONFIRMED`. If the slot is no longer available, it is marked as `FAILED`. If the retry still fails due to temporary network issues, it remains `PENDING` for a future retry.  

State Safety: The strategy guarantees that a booking is never shown as confirmed before the remote operation actually succeeds. Clear sync states such as `PENDING`, `SYNCING`, `CONFIRMED`, and `FAILED` are exposed to the UI so the student always sees the real status of the request.

## 7.4 Local storage strategies

### Kotlin

#### Room Database for Pending Operations (Juan Esteban)

Local storage is strictly utilized as a safety net for eventual connectivity. Using the Room Persistence Library, a pending_reviews table was created via the ReviewEntity. It temporarily stores the complete domain model (including studentId, tutorId, sessionId, and createdAt). This ensures that no data integrity is lost while the device is offline, allowing the app to perfectly reconstruct the NoSQL DTOs once connectivity is restored.

#### Room Database for Pending Booking Requests (Daniel Roa)

Local storage is used as a persistence layer for booking operations that cannot be completed immediately due to connectivity problems. Using the Room Persistence Library, a `booking_requests` table was added through the `BookingRequestEntity`.  

This entity stores the essential booking information required to reconstruct and retry the operation later, including `sessionId`, `studentId`, `tutorId`, `subject`, `sessionDate`, `startTime`, `endTime`, and the local synchronization status. It also stores metadata such as update timestamps and failure messages when needed.  

This approach ensures that booking requests are never lost when the device is offline. It also allows the app to preserve the correct booking lifecycle locally, so pending and failed operations can still be displayed in the Sessions screen until they are either successfully synchronized or permanently rejected by business rules.

## 7.5 Multi-threading/Concurrent strategies
### Flutter - Pending Booking Recovery Worker (Juan David Perez)
The app implements a concurrent recovery strategy for pending booking request through a dedicated new component called `PendingBookingRecoveryWorker`.

This worker is responsible for automatically retrying session bookings that were saved locally when the user experienced poor or unavailable connectivity.

It implements a non-sequentially recovering creating independent asynchronous recovery task for each pending booking and coordinates them.

Each booking recovery task can independently:
1. Check whether the session was already created using the clientRequestId.
2. Retry the transactional booking operations.
3. Remove the local pending record if the booking succeeds.
4. Discard it if the the availability slot no longer exists.
5. Keep it pending if a recovery error occurs.

```mermaid
flowchart TD
    A[Connectivity restored or sync requested] --> B{Worker already running?}

    B -- Yes --> C[Skip duplicated recovery cycle]
    B -- No --> D[Load all pending bookings]

    D --> E[Create one async recovery task per pending booking]
    E --> F[Future.wait coordinates all tasks]

    F --> G1[Recover Booking A]
    F --> G2[Recover Booking B]
    F --> G3[Recover Booking C]

    G1 --> H1{Session already exists?}
    G2 --> H2{Session already exists?}
    G3 --> H3{Session already exists?}

    H1 -- Yes --> I1[Remove local pending record]
    H2 -- Yes --> I2[Remove local pending record]
    H3 -- Yes --> I3[Remove local pending record]

    H1 -- No --> J1[Retry transactional booking]
    H2 -- No --> J2[Retry transactional booking]
    H3 -- No --> J3[Retry transactional booking]

    J1 --> K1{Slot still available?}
    J2 --> K2{Slot still available?}
    J3 --> K3{Slot still available?}

    K1 -- Yes --> L1[Create session and consume slot]
    K2 -- Yes --> L2[Create session and consume slot]
    K3 -- Yes --> L3[Create session and consume slot]

    K1 -- No --> M1[Remove invalid pending booking]
    K2 -- No --> M2[Remove invalid pending booking]
    K3 -- No --> M3[Remove invalid pending booking]

    L1 --> N[Aggregate recovery results]
    L2 --> N
    L3 --> N
    I1 --> N
    I2 --> N
    I3 --> N
    M1 --> N
    M2 --> N
    M3 --> N

    N --> O[Finish worker execution]
```

### Kotlin

#### Parallel Client-Side Joins for NoSQL (Juan Esteban)

In NoSQL databases like Firestore, data is denormalized. The reviews collection only stores the studentId, meaning the UI needs to resolve the actual names before rendering the Hub.
To prevent UI blocking and optimize network calls, a concurrent fetch strategy was implemented using Kotlin Coroutines (async / await):

1. A callbackFlow listens to real-time review updates.
2. Upon receiving documents, a new coroutineScope extracts all unique studentIds using a Set.
3. It launches parallel async requests to the users collection to resolve all names simultaneously.
4. Only when all concurrent tasks finish, the repository maps the data to the Domain model and uses send() to safely deliver the fully populated list to the UI thread.

#### Concurrent Pending Booking Sync (Daniel Roa)   

To improve recovery after connectivity is restored, the tutor booking flow uses a concurrent synchronization strategy for pending booking requests stored locally.

A repository-level synchronization process is triggered when the `NetworkMonitor` detects that the device is back online.  
The repository reads all booking requests currently marked as `PENDING` or `SYNCING` from the local Room database.  
Using Kotlin Coroutines, the sync process enters a `supervisorScope` and launches a separate coroutine for each pending booking request. This allows multiple booking retries to be processed concurrently without blocking the UI thread.  

A `Mutex` is used to prevent overlapping global sync executions, ensuring that only one recovery cycle runs at a time while still allowing individual booking operations inside that cycle to execute in parallel.  
Each coroutine independently attempts the remote Firestore booking transaction and then updates the local state based on the result:
- `CONFIRMED` if the remote booking succeeds
- `FAILED` if the slot is no longer available
- `PENDING` if the retry still fails because of temporary network problems

This strategy improves responsiveness and scalability during reconnection, especially when multiple offline booking actions were accumulated before the device regained connectivity.

## 7.6 Caching strategies

### Flutter 
The Flutter front-end for the tutor-student platform applies caching at multiple layers to improve performance, support offline scenarios, and reduce unnecessary network calls. This page documents each strategy, where it is applied, and why it was chosen.

#### UI Preference Caching — Dark Mode Theme

**Mechanism:** Persistent key-value cache via `shared_preferences`

The app stores the user's selected UI theme (light or dark mode) in `SharedPreferences` so it is restored immediately on the next launch without waiting for any network response or re-selection by the user.

When the app starts, the `ThemeController` reads the cached value synchronously before the first frame is rendered. This prevents a flash of the wrong theme during startup.

A bug was identified and fixed in Sprint 3 (issues #25, #24, #27) where stale cached theme values were being applied incorrectly to certain screens (auth pages and tutor pages), causing visual inconsistencies. The fix ensured the cached preference was read from a single source of truth and applied consistently across all routes.

**Cached data:** `theme_mode` (string: `"light"` or `"dark"`)  
**Storage:** `SharedPreferences`  
**TTL:** No expiry — preference persists until the user changes it


#### Usage Analytics Local Database Cache

**Mechanism:** Persistent local cache via SQLite (`sqflite`)

In Sprint 2, feature usage events (tab interactions, screen views) were stored directly in `SharedPreferences`. This was replaced in Sprint 3 (issue #22) with a proper SQLite database to support structured querying, higher write throughput, and more reliable data persistence under concurrent writes.

The `UsageAnalyticsService` writes events to a local SQLite table (`usage_events`) as they happen. A background isolate (see [Multithreading Strategy](./Multithreading-Strategy)) periodically flushes batches of events to the remote analytics backend. Until they are flushed and acknowledged, records remain in the local database acting as a write-behind cache.

This approach ensures no analytics events are lost if the app is closed mid-session or the network is unavailable at the time of the interaction.

**Cached data:** Feature interaction events (screen name, timestamp, action type)  
**Storage:** SQLite via `sqflite`  
**Eviction:** Records are deleted from the local table after successful sync to the backend  
**Responsible:** mreinaroca

#### Offline Booking Queue — Write-Behind Cache

**Mechanism:** Offline-first write-behind cache via SQLite

When a student attempts to book a session under poor or no connectivity, the booking is not dropped or shown as failed. Instead it is persisted locally in a `pending_bookings` SQLite table (issue #30, PR #29). This table acts as a write-behind cache: the booking is accepted immediately from the user's perspective, and a background worker retries the sync once the device regains connectivity.

The connectivity monitor listens to network state changes. When the device comes back online, the worker isolate reads all pending records from the local table and attempts to POST each one to the backend. Successfully synced bookings are removed from the local queue. Failed syncs are retried on the next connectivity event.

This strategy directly feeds the BQ answered by the Flutter app: _"What percentage of booking attempts are completed immediately versus saved as pending due to poor connectivity?"_ The local table provides the data source for this metric.

**Cached data:** Pending session booking payloads (tutor ID, student ID, date/time, subject)  
**Storage:** SQLite via `sqflite`  
**Eviction:** Record deleted after successful backend sync  
**Responsible:** iamdavidpd

#### Local Storage via SharedPreferences — Review and Tutor Statistics Cache

**Mechanism:** Persistent key-value cache via `SharedPreferences` wrapped in `LocalCacheService`

- **ReviewService:** Stores the list of reviews per tutor as JSON in `review.list.<tutorId>`.
- **TutorStatisticsViewModel:** Stores combined snapshot of statistics and rating in `tutor.statistics.combined.<userId>`.
- When a review is created or edited, the corresponding cache for the tutor is invalidated (`remove()`) to ensure the next load fetches fresh data.

**Cached data:** Tutor reviews, combined tutor statistics  
**Storage:** `SharedPreferences` via `LocalCacheService`  
**Eviction:** Invalidate specific cache key on review creation/edit  
**Responsible:** Jssoff (Jessica)  

---

#### Cache-First Strategy — Instant UI Loading

**Mechanism:** Read from local cache first, then refresh in background from Firebase

- On page load, the app reads cached data without showing a loading spinner → UI renders instantly.
- Simultaneously, a background refresh fetches fresh data from Firebase.
- When fresh data arrives, the UI updates silently, providing a smooth user experience.

**Cached data:** Tutor reviews, tutor statistics  
**Storage:** `SharedPreferences`  
**Responsible:** Jssoff (Jessica)  

---

#### Eventual Connectivity Handling — Offline to Online Sync

**Mechanism:** Connectivity-aware refresh with visual feedback

- Listens to `Connectivity().onConnectivityChanged` stream.
- If the device was offline and displaying cached data, upon reconnecting:
  - Background auto-refresh triggers without user action.
  - Yellow banner “Showing cached data” switches to blue “Updating…” during sync.
  - Banner disappears once data is up-to-date.

**Cached data:** Tutor reviews, tutor statistics  
**Storage:** `SharedPreferences`  
**Responsible:** Jssoff (Jessica)  