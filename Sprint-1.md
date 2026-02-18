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
