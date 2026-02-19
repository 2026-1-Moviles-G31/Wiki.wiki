> Here we present the word we made for the Sprint 1 deliverable

# 4. Personas:

Since we are a group of 6, we were asked to do 3 different persona profiles. 

After reviewing all the information we gathered thus far (interviews, empathy maps, observational practices, etc). We identified three relevant persona profiles, which are:

1. In high need student
2. Common tutor
3. Specific subject student
4. Analytics persona


Next, we present the profile persona artifacts for each one:

## 4.1 In high need student persona profile

This Person Profile identifies the tension between the high academic demands and the mental health of the Uniandino student. The main issue is that the technical difficulty of the courses, when combined with a reactive time management (last minute), leads to paralyzing anxiety cycles and agonizing (burnout) cycles. The pain points demonstrate that traditional autoestudy is inadequate when dealing with complex topics, highlighting the need for tools that turn frustration into independence and academic efficiency.

<img width="100%" alt="P P- estudiantes" src="https://github.com/user-attachments/assets/69a51a0e-29d2-4c3c-bc1d-149656d96e6b" />

## 4.2 Common tutor

This P.P identifies the gap between the strong academic knowledge of Uniandes tutors and their difficulty in communicating it effectively. The main issue is that, without proper tools, tutoring sessions become unstructured and less engaging, limiting both learning outcomes and income opportunities. The pain points show the need for simple tools that help tutors explain complex topics clearly and communicate better with students.

<img width="100%" alt="Tutor_PP" src="https://github.com/user-attachments/assets/ce6a4b24-b2be-4cef-9a4b-a284d0ed9d27" />

## 4.3 Specific subject student

This persona profile represents an undergraduate STEM student at Uniandes in Bogotá, aged 18–24, who receives an allowance and regularly uses both a computer and mobile devices. The student’s main goals are to pass challenging courses and improve their GPA by clearly understanding course topics and feeling confident before exams and submissions. However, they struggle with certain difficult subjects that significantly lower their overall average. These struggles are linked to several pain points: the course materials are not explained in a simple, accessible way; the official bibliography is too broad; the professor’s teaching pace is too fast; and exam questions can be much harder than what was practiced. In addition, university tutoring services are overcrowded and TAs’ schedules, methods, or level of expertise do not fully match the student’s needs. As a result, this type of persona feels at risk of failing exams, dropping courses, and delaying graduation, and needs more effective academic support to regain control over their performance.

<img width="100%" alt="profilepersona" src="https://github.com/user-attachments/assets/d715ac54-2581-4916-a7ab-b51e7e492611" />

## 4.4 Analytics persona

---

# 5. Empathy maps:

| # |              User                                 |     Link - Author        |   Description      |
|:-:|:-------------------------------------------------:|:--------------------------:|:----------------|
| 1 | Andrés                                           | [[Miguel's empathy map]] | This empathy map is based on a real user, Andrés, who is a friend of mine who constantly complains about calculus II (Integral) with me whenever go out. He has seen the course three times including this semester. You can also access directly in the platform in this [link](https://app.mural.co/t/memessssss6202/m/memessssss6202/1770145898209/b16274b45eae834e6e5ab4c37958cf863c52cc8c?sender=u043aa205cf6f9a8aed5d4699) |
| 2 | Tomás                                            | [[Juan Esteban's empathy map]] | Tomás has been a close friend of mine since high school. He's had a rough time dealing with science-based courses like calculus and physics. | 
| 3 | Jessica                                           | [[Jessica's empathy map]] | Daniel is a 7th-semester systems engineering student and proactive mentor. Though he currently helps his peers via WhatsApp, but he needs a formal platform to better organize his resources and monetize his expertise.|
| 4 | Juan                                             | [[Enrique's empathy map]] |  Juan is a last-semester student of systems engineering who tends to have trouble getting in touch with the classes' TA because he usually has a busy schedule, especially in normal office hours. | 
| 5 | Pam                                               | [[Juan David P's updated empathy map]] |Pam is a Biomedical Engineering student taking Physics for the first time. Intimidated by the competitive academic environment, she avoids asking questions in person to escape judgment, preferring to struggle alone with generic online resources rather than risk embarrassment.|
| 6 |  Santi                                            |   [[Daniel's updated empathy map]]                        | Santi is a Systems Engineering student facing difficult core courses like Algorithms on a strict budget. He treats paid tutoring as a strategic investment, exhausting all free resources first and only spending money when the risk of failing outweighs the cost.|

---
# 5. Business questions
### 5.1 The questions that should be answered with the analytics engine

Business Questions or BQ for short are formally defined as "the list of questions that should be answered with the analytics engine. But they also represent important questions all of the stakeholders have, from the development team to the final users. In the course we consider five main types. 

Here we present the 10 Business Questions for our app. The type of questions follows the distribution provided in the deliverable document. A brief descripction of each question is provided in the description:

|  #  | Type of BQ | Member                      | Business Question                                                                                                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| :-: | :--------: | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1  |     T1     | Miguel                      | What are the top 10 code locations where the app frequently crashed in the last week?                                                                             | This BQ is of interest to the development team since it enables us to identify the specific parts of the code that are generating the highest number of crashes in the last week. By analyzing telemetry data, logs, and error reports, we can prioritize debugging efforts and improve the app’s stability and performance. The results are used internally and are not directly presented to end users.                                                                                                            |
| 2 | T1 | Daniel | What device-OS combinations have the highest average app loading time and crash rate in the last 7 days? | This BQ focuses on telemetry and performance monitoring. By analyzing internal logs, crash reports, device models, Android/iOS versions, memory usage, and loading times, the development team can identify problematic device-OS combinations. The analytics engine aggregates crash frequency and average loading time per device-OS pair. The results are not presented to end users but are used internally to prioritize debugging efforts, optimize performance, and manage fragmentation issues in the mobile ecosystem. |
|  3  |     T2     | Miguel                      | Which could be my ideal tutor based on my previous requests?                                                                                                       | This BQ directly benefits student clients by recommending tutors based on historical session data, ratings, preferred subjects, and availability patterns. The analytics engine processes user interaction data to generate personalized suggestions that improve the matching process and overall user experience. The answer is presented directly to the student inside the app.                                                                                                                                  |
|  4  |     T2     | Miguel                      | Which is the soonest tutoring session that could interest me?                                                                                                      | This BQ improves the student’s experience by analyzing session availability, subject preferences, and past bookings to recommend the nearest relevant tutoring session. The goal is to increase booking opportunities and reduce friction in scheduling. The answer is displayed directly to the user as a recommendation or notification within the app.                                                                                                                                                            |
|  5  |     T2     | Miguel                      | What recommended tutoring dates-hours should I open up for making more revenue as a tutor?                                                                        | This BQ focuses on tutors by analyzing historical demand patterns, peak booking times, and subject-specific trends to recommend optimal dates and hours for opening availability. The analytics engine transforms booking data into actionable insights that help tutors maximize their revenue. The recommendations are shown directly to tutors inside the app.                                                                                                                                                    |
|  6  |     T2     | Juan David                  | Which is the ideal study material that I should check out to boost my learning based on my past tutoring sessions?                                                 | This BQ benefits students by analyzing previous tutoring sessions, covered topics, performance feedback, and learning gaps to recommend personalized study materials. The analytics engine integrates session history and academic performance indicators to provide contextual suggestions that enhance the learning process. The output is presented directly to the student within the app.                                                                                                                       | 
| 7 | T3 | Daniel | What tutoring-session cancellation patterns indicate the need for implementing a “Flexible Rescheduling” feature? | This BQ analyzes historical booking and cancellation data to detect patterns such as last-minute cancellations, recurring no-shows, or specific time slots with high cancellation rates. By aggregating cancellation frequency per time slot and user type (student/tutor), the analytics engine provides evidence to decide whether a new feature such as flexible rescheduling or automated reminders should be implemented. The answer is used internally to guide feature evolution and product strategy, and is not directly displayed as analytics to users. |
|  8  |     T3     | Juan David                  | What proportion of sessions are paid through the already implemented integrated payment **functionalities** versus off-platform methods (cash, virtual wallets, bank transfers) on a weekly basis? | This BQ helps us understand if the already implemented **functionalities** are useful enough that our users actually use them or they prefer off-platform methods because they are easier to do or simply because the implemented functionalities are down. By analyzing weekly transaction data, the team can assess adoption rates of the official payment system and identify potential revenue leakage through off-platform payments.                                                                                        |
|  9  |     T3     | Daniel                      | What functionalities use our student clients to search for a tutor in the last month?                                                                             | This BQ allows the product and development team to identify which search-related functionalities (e.g., subject filters, ratings, availability filters, price filters, recommendation tools) are most frequently used by students. By analyzing usage logs from the last month, we can evaluate the effectiveness of existing search tools and make decisions about redesigning, improving, or removing specific features. The results are used internally for feature optimization.                                 |
  10  |     T3     | Daniel                      | What functionalities spent our clients the most time in the last month?                                                                                           | This BQ focuses on understanding user engagement by measuring the time clients spend interacting with different app functionalities. By analyzing session duration and interaction data, the team can identify high-engagement features and detect underperforming ones. The insights support strategic decisions regarding feature prioritization, UI improvements, or resource allocation. The results are not directly displayed to users.                                                                        
| 11 | T4 | Daniel | What academic programs or universities generate the highest tutoring revenue per semester, and could this aggregated data support partnerships with institutions? | This BQ aims to identify revenue concentration across academic programs and institutions by aggregating transaction data, subject categories, and semester-based income. The analytics engine transforms booking and payment data into institutional-level revenue insights. The resulting information can support strategic partnerships, targeted marketing campaigns, or B2B agreements with universities. Since the main goal is to generate profit and external collaborations from internal data, it is classified as Type 4. All reported information must be anonymized and aggregated to ensure compliance with privacy regulations. |
|  12  |     T4     | Juan David, Daniel y Miguel | Which tutory-topic generate the most revenue in the last week?                                                                                                     | This BQ aims to identify which tutoring topics generated the highest revenue during the last week by analyzing transaction and booking data. The results help the business detect profitable subjects, adjust marketing strategies, and potentially create partnerships or premium offerings. The insights may also support monetization strategies or external collaborations, making this a Type 4 question.                                                                                                       
|  13 |     T5     | Juan David, Daniel y Miguel | Which tutoring-subject has increased the most in demand in the last week?                                                                                          | This BQ combines business growth analysis and user experience improvement. By analyzing booking frequency trends and comparing weekly demand changes per subject, the analytics engine identifies subjects with the highest growth rate. The results can support internal strategic decisions (e.g., promoting high-demand subjects) and also improve user experience by recommending trending topics to tutors and students. Since it mixes feature optimization and business strategy, it is classified as Type 5. |
| 14 | T5 |  Daniel | Which tutoring subjects with rapid week-over-week demand growth also show lower average tutor availability, and how should this influence pricing or promotion strategies? | This BQ combines business growth analysis (Type 4) with feature and UX optimization (Type 3/2). The analytics engine compares weekly booking growth rates per subject with tutor availability metrics and average response time. By aggregating demand growth and supply shortage indicators, the system identifies subjects with increasing demand but limited availability. The insights can be used internally to adjust dynamic pricing, promote tutor onboarding in high-demand areas, and recommend trending subjects to users. Since it mixes business optimization and user experience improvement, it is classified as Type 5. |





---
# 6. VD Map
### 6.1 The Visualization-data map
To make the VD Map artifact, we made a top-to-bottom process since we had already made the Business Questions we thought and designed how the data-flow could be to respond to each of the BQ proposed. The following figure shows the VD map proposed for our application. It is based on the 10 Business Questions proposed on last section. A full version on draw.io can be accessed via this [link.](https://drive.google.com/file/d/1pyzKOPbnsQ39mtNis1wemIZ4Ulntt6LJ/view?usp=sharing)

<img width="1219" height="943" alt="Captura de pantalla 2026-02-19 081239" src="https://github.com/user-attachments/assets/bbf72f44-aa7a-4005-96c3-e24810d7b85c" />

---

# 8. Functional Scenarios

| # |    Scenario Name     | Persona |      Execution Context      |           User Action          |          System Reaction          |
|:-:|:--------------------:|:-------:|:----------------------------|:-------------------------------|:----------------------------------|
| 1 |Finding a Tutor for a Niche Technical Blockage.|Alex (student)|It is Thursday at 9:00 PM. Alex is in the university library working on a final project for "Database Management." He is stuck on a specific SQL optimization error and his submission is due the next morning. He is stressed and needs immediate, specific help, not general theory.|Alex opens the app and uses the search bar. He types "SQL" and applies the filter "Available Now". He selects a tutor named "Maria" who has a "Database Expert" badge. He taps "Book Instant Session" for a 30-minute slot.|The system queries the active tutor pool for the "SQL" tag and "Online" status. Upon confirmation, the system instantly blocks Maria’s slot, processes the payment hold, and generates a meeting.|
| 2 |Monetizing Academic Success.|Maria (tutor)|Friday afternoon. Maria has just finished her semester with high grades in Physics II. She wants to offer tutoring but only during her free gaps between classes on Tuesdays and Thursdays.|Maria navigates to the "Tutor Dashboard" and clicks "Add New Subject." She selects "Physics II" from the curriculum list and uploads her transcript as proof of competence. She then goes to "My Calendar" and selects specific 2-hour blocks on Tuesday/Thursday afternoons. She sets her rate to $40.000/hour.|The system ingests the transcript for backend verification (changing her status to "Pending Verification"). It updates the global scheduling algorithm so she only appears in search results for those specific Tuesday/Thursday windows.|
| 3 |Automated Logistics and Context Delivery|Maria (tutor)|Tuesday, 1:50 PM (10 minutes before a scheduled session). Maria is finishing lunch at the cafeteria. She has a session coming up but doesn't remember the student's specific topic.|Maria receives a Push Notification titled "Upcoming Session in 10 min." She taps it to open the "Session Detail" view. She reviews the student's note: "Struggling with Angular Momentum problems." She taps the "Check-In" button to confirm she is active and heading to the location.|The notification service triggers the alert based on the session_start_time. The system pulls the specific "Topic Request" data entered by the student during booking. When Maria clicks "Check-In," the system sends a notification to the student: "Your tutor Maria is reviewing your topic and will be there in 10 minutes."|
| 4 |Closing the Loop with Reviews|Alex (student)|Tuesday, 3:05 PM. The session with Maria has just ended. Alex feels confident he can now finish his assignment. He is walking to his next class.|As Alex closes the session on his screen, a "Rate Your Experience" modal appears. He selects 5 Stars and selects the pre-filled tags "Patient" and "Knowledgeable." He adds a short comment: "Great explanations, very clear."|The system saves the rating to the User_Reviews table linked to Maria’s ID. It triggers a recalculation of Maria’s public rating (e.g., updating from 4.7 to 4.8). It automatically releases the payment from escrow to Maria’s digital wallet and sends Alex a digital receipt.|
| 5 |                      |         |                             |                                |                                   |
| 6 |                      |         |                             |                                |                                   |
| 7 |                      |         |                             |                                |                                   |
| 8 |                      |         |                             |                                |                                   |
| 9 |                      |         |                             |                                |                                   |
| 10 |                      |         |                             |                                |                                   |
| 11 |                      |         |                             |                                |                                   |
| 12 |                      |         |                             |                                |                                   |

# 9. Quality Scenarios

- Scenario 1 — Low-vision student browsing tutor profiles

| Scenario name | Accessibility under maximum font scaling and screen reader activation |
|---------------|------------------------------------------------------------------------|
| Quality attributes | Accessibility, Usability |
| App status and context | A student with low vision is using the app to browse tutor profiles and compare hourly rates and qualifications. The app is in the foreground displaying the tutor catalog. |
| Changes in the context | The student increases the system font size to the maximum level and enables the screen reader (TalkBack/VoiceOver). The student attempts to tap a tutor card to view availability. |
| System reaction | The app scales all text and UI elements proportionally without clipping or overlapping. All images, rating components, and action buttons expose descriptive accessibility labels, allowing full navigation and booking via screen reader. |
| Response measure | 100% of interactive elements are accessible via screen reader. No UI overlap at 200% font scaling. |

- Scenario 2 - Session reminder arrives in a no-signal area

| Scenario name | Session reminder arrives in a no-signal area |
|---------------|----------------------------------------------|
| Quality attributes | Eventual connectivity, resilience |
| App status and context | A student has a tutoring session scheduled in 30 minutes. The app is running in the background and a push notification reminder is about to be triggered. The student is commuting on the subway. |
| Changes in the context | The phone enters a tunnel and loses all network connectivity just before the reminder is sent by the server. |
| System reaction | The app queues the reminder locally and displays it as a local notification when connectivity is restored. If the session starts before reconnection, the app still shows the last cached session details (tutor name, subject, time, and modality) so the student can act without internet access. |

- Scenario 3 — Memory pressure during image-heavy tutor catalog browsing

| Scenario name | Memory pressure during image-heavy tutor catalog browsing |
|---------------|------------------------------------------------------------|
| Quality attributes | Performance, resilience |
| App status and context | A student is scrolling through the tutor catalog, which loads profile photos and rating widgets for each tutor. Several other apps are open in the background on a low-end device with limited RAM. |
| Changes in the context | The Android OS triggers a low-memory warning (onTrimMemory / onLowMemory). The system starts reclaiming memory from background apps. |
| System reaction | The app releases non-visible image bitmaps from memory and switches to lazy-loading placeholders for off-screen tutor cards. The app saves the current scroll position and filters applied so that if it is killed and relaunched, the student is returned to the same state without data loss. |

- Scenario 4 — Simultaneous booking requests for the same tutor slot

| Scenario name | Simultaneous booking requests for the same tutor slot |
|---------------|--------------------------------------------------------|
| Quality attributes | Scalability, availability, resilience |
| App status and context | A popular tutor has one remaining time slot that is visible to multiple students at the same time. The server is handling a peak traffic load (e.g., start of semester). |
| Changes in the context | Two students tap "Book session" for the same time slot within milliseconds of each other, creating a potential race condition on the backend. |
| System reaction | The server applies optimistic locking on the time slot. Only the first confirmed request books the slot; the second student immediately receives an in-app message stating the slot is no longer available and is shown the tutor's next available time slots, preventing double-booking and data inconsistency. |

- Scenario 5 — International student using the app in a different locale

| Scenario name | International student using the app in a different locale |
|---------------|------------------------------------------------------------|
| Quality attributes | Internationalization, usability |
| App status and context | An international student whose device is set to a non-English locale (e.g., Spanish) and uses a 24-hour clock opens the app to schedule a session with a tutor. |
| Changes in the context | The student navigates to the session booking screen to select a date and time slot. The device locale is es-CO with a 24-hour format and DD/MM/YYYY date format. |
| System reaction | The app displays all dates, times, and currency values according to the device locale settings. Session times are shown in 24-hour format, dates in DD/MM/YYYY, and any prices in the local currency format. No text is truncated or overlapping due to string length differences between languages. |


- Scenario 6 — Tutor receives last-minute session details on a slow network

| Scenario name | Tutor receives last-minute session details on a slow network |
|---------------|---------------------------------------------------------------|
| Quality attributes | GUI responsiveness, performance, usability |
| App status and context | A tutor is away from Wi-Fi and opens the app 10 minutes before a session starts to review the student's name, subject, and performance rating. The device is connected via a 2G/Edge network with high latency. |
| Changes in the context | The tutor taps on the upcoming session card. The network round-trip time is over 3 seconds and packet loss is occurring. |
| System reaction | The app immediately displays cached session data (student name, subject, session type) from the last successful sync, clearly indicating the last update time. A background refresh is triggered and a loading indicator is shown for live data (e.g., updated rating). The UI remains fully interactive and does not block the tutor from viewing available information while waiting for the network response. |
