> _Ethics video [link](https://youtu.be/lJIdVsXCXFA)_

# 1. Business Questions Implemented

| # | Type of BQ | Member        | Question                                                                | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|:-:|:----------:|---------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 |     T3     | Miguel Reina  | What functionalities spent our clients the most time in the last month? | Understanding which functionalities users spend the most time on is critical for making informed decisions about our app. By identifying the most engaged features, the development team can prioritize improvements where they have the highest user impact, allocate resources efficiently, and avoid investing in features that users rarely interact with. For a platform where student success depends on seamless access to tutors, sessions, and learning tools, this data directly informs UX improvements that can increase retention and satisfaction. It also reveals unexpected usage patterns. For example, if students spend significantly more time on the Explore tab than on booking sessions, it may indicate friction in the booking process that needs to be addressed. |
| 2 |     T2     | Jessica Garay | Which could be my ideal tutor based on my previous requests?            |    Identifying an ideal tutor based on a user’s past requests enables a more personalized and efficient learning experience. By analyzing preferences such as subjects, teaching styles, and past interactions, the platform can recommend tutors who better match the user’s needs, reducing search time and improving session satisfaction. From a product perspective, this increases engagement and booking rates, while also helping uncover patterns like mismatches or changing learning goals. Ultimately, it enhances user retention and ensures a more seamless and effective tutoring experience.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
| 3 |     T1     |  Juan Esteban López  |    What are the top 10 code locations where the app frequently crashed in the last week?                                                               |   Implementing this Type 1 business question is essential for maintaining technical stability as we introduce new features in Sprint 2. By aggregating telemetry data, logs, and error reports to pinpoint the exact code locations causing the highest number of crashes, the development team can proactively prioritize debugging efforts and improve the app’s overall performance without guessing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 4 |       T2     |     Enrique          |  How does the time of day influence user interaction with tutors on the platform?                                                                       |  Understanding how user behavior changes depending on the time of day allows the application to deliver a more context-aware experience. By adapting the interface with personalized greetings and showing relevant tutors based on the current time, the app can better align with user needs at different moments (e.g., after school vs. evening study time). This insight helps improve user engagement, optimize content visibility, and create a more natural and intuitive interaction, ultimately increasing user satisfaction and retention.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 5 | T4.         | Juan David Perez      | Which tutory-topic generate the most revenue in the last week? | Although the app is still in an early stage of development, it is important to identify which tutor-topic combinations generate the highest revenue. This insight would help prioritize and promote the most profitable offerings, enabling the platform to make more informed business and marketing decisions from the beginning.              |
| 6 |     T2       |    Daniel Roa           |   How can the user’s location be used to recommend nearby tutors?                                                                      |   Using the device’s GPS sensor to identify the user’s location allows the app to provide more relevant and context-aware recommendations. By displaying nearby tutors, the platform reduces the time users spend searching and increases the likelihood of booking sessions with accessible tutors. This improves user experience, enhances engagement, and provides a more personalized service by adapting to the user’s real-world context. Additionally, it can reveal geographic patterns in demand, helping optimize tutor availability and platform growth strategies.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          

# 2. Analytics Pipeline (AP)

For the usage tracking system, we built an analytics pipeline that collects and visualizes how users interact with the app. On the Flutter/Kotlin side, events are queued locally and sent in batches via HTTP POST to a FastAPI backend we deployed on Railway. Each event captures information like the page visited, the feature used, how long the user spent there, and a session ID. The backend then stores all of this in a PostgreSQL database, also hosted on Railway. To actually see the data, we built a small React dashboard that fetches all the events from the backend and uses D3.js to render bar charts showing average time spent per page and per feature. We also added a dual-handle time range slider so you can filter the data by a specific time window, which makes it easier to analyze usage patterns from a particular session or day.

We decided to structure the architecture this way because having a standalone backend with a REST API means it can serve both interfaces independently. The Front app uses it to send data, while the React dashboard uses it to read and display that same data. Neither GUI is tied to the other, so we could swap out or update one without affecting the other at all. It also means that if we ever needed to add a third interface down the line, it would just be a matter of connecting it to the same API.

<img width="1440" height="auto" alt="image" src="https://github.com/user-attachments/assets/05ce9766-0be3-4f74-a010-3dda815a42ef" />



# 3. Architectural Design (AD)


This diagram the end-to-end system architecture and data flow for the Tutoring Application. The system is built using a modern Android Clean Architecture approach, heavily utilizing the Model-View-ViewModel (MVVM) pattern and reactive data streams.

### High-Level Architecture:

```mermaid
---
config:
  layout: dagre
---
graph LR
    subgraph Clients_Layer [1. Clients / UI Layer]
        UI_Home[HomeScreen]
        UI_Auth[LoginScreen / SignUpScreen]
    end
    
    subgraph Services_Layer [2. App Services & Adapters]
        VM_Home["HomeViewModel <br/>(Adapter/Controller)"]
        VM_Auth["AuthViewModel <br/>(Adapter/Controller)"]
        
        Rules["Business Rules <br/>(e.g., Ideal Tutor Filter)"]
        Entities((Domain Entities <br/>Student, Tutor, Session))
    end
    
    subgraph Repository_Layer [3. Repository Layer]
        Repo[HomeRepository / AuthRepository]
        Mapper["Mappers <br/>(Adapter Pattern)"]
        DTO["Standardized DTOs <br/>(TutorDto, UserDto)"]
    end
    
    subgraph DAO_Layer [4. DAO / Abstract Factory]
        SDK_Firestore["Firebase Firestore SDK <br/>(NoSQL DAO)"]
        SDK_Auth["Firebase Auth SDK <br/>(Auth DAO)"]
    end
    
    subgraph DB_Layer [5. Database]
        DB["Firebase Cloud <br/>(DB Servers)"]
    end
    
    UI_Home -- "Events" --> VM_Home
    UI_Auth -- "Events" --> VM_Auth
    
    VM_Home -- "State Flow" --> UI_Home
    VM_Auth -- "State Flow" --> UI_Auth

    VM_Home -- "Requests Data" --> Repo
    VM_Auth -- "Requests Auth" --> Repo

    Repo -- "Converts with" --> Mapper
    Mapper -.->|"Reads from"| DTO
    Mapper -.->|"Transforms into"| Entities

    Repo -- "Queries" --> SDK_Firestore
    Repo -- "Credentials" --> SDK_Auth

    SDK_Firestore -- "Returns Data" --> DTO
    SDK_Auth -- "Returns Data" --> DTO

    SDK_Firestore ==>|"Network / Sockets"| DB
    SDK_Auth ==>|"Network / Sockets"| DB
    
    classDef ui fill:#e3f2fd,stroke:#1e88e5,stroke-width:2px,color:#000
    classDef vm fill:#fff3e0,stroke:#fb8c00,stroke-width:2px,color:#000
    classDef repo fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#000
    classDef dao fill:#fce4ec,stroke:#e53935,stroke-width:2px,color:#000
    classDef db fill:#eceff1,stroke:#546e7a,stroke-width:2px,color:#000

    class UI_Home,UI_Auth ui
    class VM_Home,VM_Auth,Rules,Entities vm
    class Repo,Mapper,DTO repo
    class SDK_Firestore,SDK_Auth dao
    class DB db
```

### Rationale

This application is built strictly upon Clean Architecture principles combined with the Model-View-ViewModel (MVVM) presentation pattern. The primary goal of this design is the Separation of Concerns (SoC): ensuring that core business rules remain entirely decoupled from external frameworks, user interfaces, and databases.

To achieve this highly decoupled flow, the system implements several structural and behavioral design patterns:

#### 1. MVVM & The Controller/Adapter Pattern
Components: Clients / UI Layer and App Services (ViewModels).

In modern mobile development, the UI must be "dumb" and reactive. By utilizing the MVVM pattern, the UI components only observe state changes. The ViewModels act as Controllers/Adapters that translate user events into domain-level requests. This guarantees that UI redesigns will never break the underlying business logic.

#### 2. The Repository Pattern
Components: Repository Layer.

The Domain and Service layers must never know that Firebase exists. The Repository pattern establishes a firm boundary between the app's internal logic and the external data source. By doing this, we abstract the origin of the data. If the project scales and requires a migration from Firebase to a custom backend (like a Spring Boot REST API), only the Repository implementation changes. The rest of the application remains completely untouched. Furthermore, this pattern enables robust Unit Testing by allowing us to inject mock repositories.

#### 3. Data Transfer Object (DTO) Pattern
Components: DTOs within the Repository Layer.

DTOs are standardized, flat objects used strictly to encapsulate the network payload. External databases like NoSQL return raw, unstructured, and often nullable JSON data. We chose the DTO pattern to act as a secure boundary, preventing these fragile network structures from bleeding into our core application. They contain absolutely no business logic or executable methods.

#### 4. The Adapter Pattern
Components: Mappers within the Repository Layer.

External databases and internal app logic speak different languages. While Firebase returns flexible DTOs, our application's business rules require strict, non-nullable Kotlin Domain Entities (Student, Tutor) to function safely. The Mapper acts as the structural Adapter, taking the DTO as input and translating it into a robust Domain Entity before passing it up to the Services layer.

#### 5. DAO Pattern
Components: DAO / Abstract Factory Layer (Firebase Firestore SDK & Auth SDK).

Instead of writing manual SQL/NoSQL queries and building a complex Abstract Factory to manage low-level network sockets, we leverage the Firebase SDK as our DAO. It handles the underlying complexity of caching, thread management, and real-time socket connections. It provides a clean, abstract API (like .collection() and .whereEqualTo()) for the Repository to consume, fulfilling the role of the infrastructure layer.


# 4. List of implemented features (IF)

| # | Feature                                                                                                                                                  | Member                 | Programming Language / Framework   |
|:-:|----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|------------------------------------|
| 1 | Navigation Bar and routing (stack) allowing the user (student) to navigate different pages. Feature Usage tracking from GUI to back to analytics front.  | Miguel Reina           | Flutter / Dart - python - react/d3 |
| 2 | Authentication via Sign up and Login                                                                                                                     | Juan Esteban López     | Kotlin                             |
| 3 | Student's home screen, allowing the user (Student) to see different Tutors to choose from                                                                | Juan Esteban López     | Kotlin                             |
| 4 | Listing all of the tutors in the home page                                                                                                               | Jessica Garay          | Flutter                            |
| 5 | Context aware theme (Light-Dark mode) according to the settings of the device, or according to time                                                      | Juan David Perez       | Flutter                            |
| 6 | Login using biometrics sensors                                                                                                                           | Juan David Perez       | Flutter                            |
| 7 | Time based personalized greeting on the student's home screen, adapting content depending on the time of day Your Name Kotlin                            | Enrique Gómez Gonzalez | Kotlin                             |
| 8 | Recommendation system showing tutors based on the user’s last viewed or searched subject Your Name Kotlin                                                | Enrique Gómez Gonzalez | Kotlin                             |
| 9 | geolocalization system for cheaking tutors near by   | daniel Roa | Kotlin                             |
| 10 | Edit the profile and upload photos with the camera   | Jessica Garay| Flutter                          |


# 5. Architectural and design patterns implemented

| # |  Architectural/Design Pattern Implemented |                       Member                      |                                                       Rationale                                                       |
|:-:|:-----------------------------------------:|:-------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------:|
| 1 | MVVM (Model-View-ViewModel)               | LoginViewModel, SignUpViewModel, ProfileViewModel | The UI observes state from the ViewModels and delegates authentication and profile loading logic to them.             |
| 2 | Repository Pattern                        | AuthRepository, FirebaseAuthRepositoryImpl        | Access to Firebase is abstracted behind an interface, decoupling the business logic from the data source.             |
| 3 | Dependency Injection                      | Hilt modules in AppModule.kt                      | FirebaseAuth, FirebaseFirestore, and the repository are injected, improving testability and reducing coupling.        |
| 4 | Unidirectional Data Flow / State Hoisting | StateFlow + collectAsState in Compose screens     | State flows from the ViewModel to the UI, and user events return to the ViewModel through callbacks.                  |
| 5 | Navigation Pattern                        | NavHost + composable routes in MainActivity.kt    | Navigation between login, signup, home, and profile screens is centralized and separated from each individual screen. |
| 6 | Helper/Service Abstraction                | LocationHelper                                    | GPS and geocoding logic is separated from the UI to keep ProfileScreen cleaner and more modular.                      |

# 6. GUI views implemented

| # |                 Feature                | Member       | Programming Language |
|:-:|:--------------------------------------:|--------------|----------------------|
| 1 | Navigation Bar + main page  + terms page | Miguel Reina       | Flutter / Dart |
| 2 | Sign up & Login                          | Juan Esteban López | Kotlin         |
| 3 | Student's Home Screen + navigation bar   | Juan Esteban López | Kotlin         |
| 4 | Sign up & Login                          | Jessica Garay      | Flutter        |
| 5 | Profile view                             | Jessica Garay      | Flutter        |
| 6 | Tutor's Home Screen                      | Jessica Garay      | Flutter        |
| 7 | "Explore" student view                   | Jessica Garay      | Flutter        |
| 8 | 'My sessions' student view               | Juan David Perez   | Flutter        |
| 9 |   "Good Morning/Afternoon user" message welcoming user based on context         | Enrique Gomez Gonzalez   | Kotlin       |
| 10 | Recomendation panel based on tutors of the last subject viewed            | Enrique Gomez Gonzalez   | Kotlin          |
| 11 | Profile view with user information and current location | Daniel Roa Uribe | Kotlin |




