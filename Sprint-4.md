# Sprint 4 deliverable
---
# 1. Value proposition and justification

---
# 2. Implemented micro-optimizations

Here is a summary of the implemented micro-optimizations made for this Sprint
| Microptimization strategy | Repository / App | Feature involved | Team Member |
|---|---|---|---|
| Usage of `const` constructors as much as possible | Flutter | NavigationBar for student and tutor menu | Miguel Reina |
|  |  |  | Juan David  |
|  |  |  | Jessica |
|  |  |  | Juan Esteban |
|  |  |  | Daniel | 

## 2.1. Usage of `const` constructors as much as possible (by Miguel Reina)

The official [Flutter documentation](https://docs.flutter.dev/perf/best-practices) recommends marking constant objects with const wherever possible. This tells the Flutter engine to skip re-rendering widgets that haven't changed, reducing work on the main thread and keeping the UI smooth

<img width="1436" height="auto" alt="image" src="https://github.com/user-attachments/assets/a57ba38e-532a-47f4-a36f-5f93283bf519" />

Thus, we made changes primarily to the navigation bars the app (student navigation bar and tutor navigation bar) since they are one of the UI elements that change the most in our app. 


---
# 3. List of implemented features (IF)
| # | Feature | Member | Programming Language / Framework |
|:-:|---------|--------|----------------------------------|
| 1 | Concurrent workers to sync the pending sessions when the app is back online | Juan David Pérez | Flutter |
| 2 | Booking a session at a specific date and time after fetching the availability slots | Juan David Perez | Flutter  |
| 3 |   |   |   |                                                        

---
# 4. GUI views implemented
| # |                 Feature                | Member       | Programming Language |
|:-:|:--------------------------------------:|--------------|----------------------|
| 1 | 'Book session' student view | Juan David Pérez | Flutter |
| 2 |   |   |   |
| 3 |   |   |   |

---
# 5. Business Questions implemented
| # | Member | BQ implemented | Answer Location | Subgroup |
|:-:|--------|----------------|-----------------| -------- |
| 1 | Juan David Perez | Which subjects show the highest tutoring demand and could become opportunities for academic partnerships? | Analytics Front | Flutter |
| 2 |   |   |   |   |
| 3 |   |   |   |   |                                                      

---
# 6. Eventual connectivity strategies

---
# 7. Local storage strategies


# 8. Multi-threading/Concurrent strategies
## Flutter - Pending Booking Recovery Worker (Juan David Perez)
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
---

# 9. Caching strategies
---