# 1. Business Questions Implemented

| # | Type of BQ | Member        | Question                                                                | Rationale                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|:-:|:----------:|---------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 |     T3     | Miguel Reina  | What functionalities spent our clients the most time in the last month? | Understanding which functionalities users spend the most time on is critical for making informed decisions about our app. By identifying the most engaged features, the development team can prioritize improvements where they have the highest user impact, allocate resources efficiently, and avoid investing in features that users rarely interact with. For a platform where student success depends on seamless access to tutors, sessions, and learning tools, this data directly informs UX improvements that can increase retention and satisfaction. It also reveals unexpected usage patterns. For example, if students spend significantly more time on the Explore tab than on booking sessions, it may indicate friction in the booking process that needs to be addressed. |
| 2 |     T2     | Jessica Garay | Which could be my ideal tutor based on my previous requests?            |    Identifying an ideal tutor based on a user’s past requests enables a more personalized and efficient learning experience. By analyzing preferences such as subjects, teaching styles, and past interactions, the platform can recommend tutors who better match the user’s needs, reducing search time and improving session satisfaction. From a product perspective, this increases engagement and booking rates, while also helping uncover patterns like mismatches or changing learning goals. Ultimately, it enhances user retention and ensures a more seamless and effective tutoring experience.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
| 3 |     T1     |  Juan Esteban López  |    What are the top 10 code locations where the app frequently crashed in the last week?                                                               |   Implementing this Type 1 business question is essential for maintaining technical stability as we introduce new features in Sprint 2. By aggregating telemetry data, logs, and error reports to pinpoint the exact code locations causing the highest number of crashes, the development team can proactively prioritize debugging efforts and improve the app’s overall performance without guessing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 4 |            |               |                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 5 |            |               |                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 6 |            |               |                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             

# 2. Analytics Pipeline (AP)

# 3. Architectural Design (AD)

## Kotlin diagram

This document outlines the end-to-end system architecture and data flow for the Tutoring Application. The system is built using a modern Android Clean Architecture approach, heavily utilizing the Model-View-ViewModel (MVVM) pattern and reactive data streams.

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

1. **Separation of Concerns:** Each layer has a single, strictly defined responsibility. The UI (Jetpack Compose) only handles rendering pixels and capturing user input. The Firebase SDK exclusively handles network requests. Because they are decoupled, a change in the UI does not affect the database logic, and vice versa.
2. **Scalability and Replaceability:** By utilizing the Repository and Adapter patterns, the UI and Domain layers are completely isolated from Firebase. If the project scales and requires a migration from Firebase to a custom REST API, only Layer 4 (the DAO) needs to be rewritten.
3. **Testability:** ViewModels communicate with a Repository interface rather than calling Firebase directly. This allows the team to inject "Mock" repositories during testing, enabling automated Unit Tests on business rules without requiring a live internet connection or a real database.


# 4. List of implemented features (IF)

| # |                            Feature                            | Member       | Programming Language |
|:-:|:--------------------------------------------------------------|--------------|----------------------|
| 1 | Navigation Bar, allowing the user (student) to navigate different pages | Miguel Reina | Flutter / Dart       |
| 2 |    Authentication via Sign up and Login                      |Juan Esteban López|      Kotlin       |
| 3 |Student's home screen, allowing the user (Student) to see different Tutors to choose from|Juan Esteban López|Kotlin|
| 4 |  Listing all of the tutors in the home page                   |        Jessica Garay      |          Flutter            |
| 5 | Context aware theme (Light-Dark mode) according to the settings of the device, or according to time | Juan David Perez | Flutter |
| 6 |                                                               |              |                      |

# 5. Architectural and design patterns implemented

| # | Architectural/Design pattern implemented | Member | Rationale |
|:-:|:----------------------------------------:|--------|-----------|
| 1 |                                          |        |           |
| 2 |                                          |        |           |
| 3 |                                          |        |           |
| 4 |                                          |        |           |
| 5 |                                          |        |           |
| 6 |                                          |        |           |

# 6. GUI views implemented

| # |                 Feature                | Member       | Programming Language |
|:-:|:--------------------------------------:|--------------|----------------------|
| 1 | Navigation Bar + main page               | Miguel Reina       | Flutter / Dart |
| 2 | Sign up & Login                          | Juan Esteban López | Kotlin         |
| 3 | Student's Home Screen + navigation bar   | Juan Esteban López | Kotlin         |
| 4 | Sign up & Login                          | Jessica Garay      | Flutter        |
| 5 | Profile view                             | Jessica Garay      | Flutter        |
| 6 | Tutor's Home Screen                      | Jessica Garay      | Flutter        |
| 7 | 'My sessions' student view               | Juan David Perez   | Flutter        |





