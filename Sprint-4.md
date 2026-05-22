# Sprint 4 deliverable
---
# 1. Value proposition and justification

---
# 2. Implemented micro-optimizations

Here is a summary of the implemented micro-optimizations made for this Sprint
| Microptimization strategy | Repository / App | Feature involved | Team Member |
|---|---|---|---|
| Usage of `const` constructors as much as possible | Flutter | NavigationBar for student and tutor menu | Miguel Reina |
| Usage of `wait` to load the upcoming and history sessions non-sequentially | Flutter | Sessions page and both of its tabs | Juan David  |
| Implementation of a 300ms debouncer for the typing search bar | Flutter | Home page and its search | Juan David |
| Usage of onChangedEnd for the price range bar | Flutter | Home page and it price range | Juan David |
|  |  |  | Jessica |
|  |  |  | Juan Esteban |
|  |  |  | Daniel | 

## 2.1. Usage of `const` constructors as much as possible (by Miguel Reina)

The official [Flutter documentation](https://docs.flutter.dev/perf/best-practices) recommends marking constant objects with const wherever possible. This tells the Flutter engine to skip re-rendering widgets that haven't changed, reducing work on the main thread and keeping the UI smooth

<img width="1436" height="auto" alt="image" src="https://github.com/user-attachments/assets/a57ba38e-532a-47f4-a36f-5f93283bf519" />

Thus, we made changes primarily to the navigation bars the app (student navigation bar and tutor navigation bar) since they are one of the UI elements that change the most in our app. 

## 2.2. Usage of `wait` to load the upcoming and history sessions non-sequentially (Juan David)
[Video for subsections 2.2. - 2.3. - 2.4.](https://youtu.be/dSx85fVS4ac?si=5c0rLBVbiVvoi8BC)

Initially the application was loading sequentially the upcoming sessions and then the history sessions, causing a little delay since history had to wait for upcoming to load:

<img width="572" height="355" alt="image" src="https://github.com/user-attachments/assets/f71c37a3-0260-4e51-b82a-f565ef80da79" />

To micro-optimize this, it was decided that it would be better to load both of the concurrently using `wait` as shown in the following snippet:

<img width="545" height="361" alt="image" src="https://github.com/user-attachments/assets/9ed67c73-fb9b-4cc2-aa5c-1d27076de5b0" />

So now the app would fetch both of them at the same time reducing delay.

## 2.3. Implementation of a 300ms debouncer for the typing search bar
[Video for subsections 2.2. - 2.3. - 2.4.](https://youtu.be/dSx85fVS4ac?si=5c0rLBVbiVvoi8BC)

When the searching bar was used, the application would to start to look for what was being typed right away:

<img width="646" height="400" alt="image" src="https://github.com/user-attachments/assets/7425c589-a02d-4d14-88de-2c3c1d6a4fa3" />

This could affect the performance in a bad way since it would try to search as soon as something is typed, even when there is typos or there is a fast typing; overlapping several searches. To avoid this, it was decided a debunker had to be implemented so the searches would delay 300ms on every typed letter allowing the user to finish typing what it is searching for or correct typos. This was implemented in the following way:

1. A Timer was declared at the start of the class (and also its disposition).

<img width="545" height="491" alt="image" src="https://github.com/user-attachments/assets/c69ac104-d5e8-4add-9af0-2e733b9b96b8" />

2. A timer cancel every time a letter is typed, and restart its 300ms. Once it is done, the query proceeds.

<img width="674" height="298" alt="image" src="https://github.com/user-attachments/assets/feda1e5b-3ee0-40e7-94ff-914c8fca3744" />

This reduces the cpu used on every query since it will not be searching after every letter is typed, but it will wait for a bit.

## 2.4. Usage of onChangedEnd for the price range bar
[Video for subsections 2.2. - 2.3. - 2.4.](https://youtu.be/dSx85fVS4ac?si=5c0rLBVbiVvoi8BC)

Initially, when the price range bar was used, it would start to filter after every single pixel of movement, since it was acting onChange:

<img width="633" height="206" alt="image" src="https://github.com/user-attachments/assets/9dd86593-1541-40a7-82cb-55efde5e6394" />

But with this micro-optimization, the price range bar will wait until the onChangeEnd to start the query:

<img width="657" height="207" alt="image" src="https://github.com/user-attachments/assets/6ad516a6-3146-4f0b-8449-4e5b0fbe612e" />

This improve the performance in the same way as subsection 2.3. because it would make the query to wait for a bit before it starts, stopping unnecessary queries.

---
# 3. List of implemented features (IF)
| # | Feature | Member | Programming Language / Framework |
|:-:|---------|--------|----------------------------------|
| 1 | Concurrent workers to sync the pending sessions when the app is back online | Juan David Pérez | Flutter |
| 2 | Booking a session at a specific date and time after fetching the availability slots | Juan David Perez | Flutter  |
| 3 |  Offline-first Tutor Reviews Hub with eventual connectivity sync | Juan Esteban Lopez  | Kotlin |
| 4 | Session Lifecycle Management | Juan Esteban Lopez | Kotlin |                                                        

---
# 4. GUI views implemented
| # |                 Feature                | Member       | Programming Language |
|:-:|:--------------------------------------:|--------------|----------------------|
| 1 | 'Book session' student view | Juan David Pérez | Flutter |
| 2 |  'Write Review' Dialog | Juan Esteban Lopez  | Kotlin  |
| 3 |  Tutor Reviews Hub | Juan Esteban Lopez  | Kotlin  |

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