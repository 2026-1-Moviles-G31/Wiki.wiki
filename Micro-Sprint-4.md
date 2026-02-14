# 1. Descriptions of the problem and the proposed solution

As a group, we decided to tackle the **tutoring problem** based on the process made in [MS3](Micro-Sprint-3).

As a reminder, the problem consists of two groups: students who are struggling in various subjects and tutors, who are people who have excelled in university classes and are looking for a way to capitalize on their knowledge. The subsequent table represents the _description of the problem_ based on [MS2](Micro-Sprint-2) and the _solution description_ based on [MS3](Micro-Sprint-3).

| **Problem** | **Description** |
|---|---|
| Tutoring Problem | University students often develop highly specialized skills and knowledge through courses, projects, and intensive use of academic tools, yet struggle to find someone who can clearly answer their questions when they get stuck. Even though there are advanced students nearby who understand exactly those topics and could effectively support their peers, there is no easy, structured way for both sides to find each other. As a result, many students waste time searching for help on generic forums, waiting for office hours, or relying on friends who may not fully grasp the subject, while experienced students miss out on opportunities to share their expertise and earn extra income. This disconnect creates frustration, slows down learning, and leaves a significant amount of peer knowledge underutilized within the university environment. |
| Our proposed solution | We propose a mobile application that aims to link students with suitable tutors for various academic subjects. It enables students to explore a directory of tutors, evaluate their hourly fees, schedules, and credentials, and arrange sessions that fit their needs. Each tutor's profile offers information like teaching background, reviews, and open time slots, helping students make informed choices and book easily. Tutors, in turn, receive crucial details about upcoming sessions, such as the subject, student's name, and their performance assessment. Both participants get automated reminders before each session to ensure they are on time and engaged. The system also specifies if sessions are online or in-person, allowing for better planning and an improved overall user experience. |

# 2. Analytics persona
### 2.1 The fourth persona: the analytics persona
This persona represents an external stakeholder who has interest in the student's tutoring demand within the app. They may have this interest because they form part of an external organization (such as the University of the Andes) who wants to gather data and understand which topics and tutoring demands students require. This way, the organization can make a better decision making related to their academic strategies for their students. 


<img width="1000" height="auto" alt="Analytics P P" src="https://github.com/user-attachments/assets/f1eeb34a-6158-406e-864f-04a00a99b61d" />


# 3. PAS list
> _Based on our professor Mario, we made an organized table for describing the PAS list, each row representing a PAS. He said it could be a diagram or an organized table, as long as it was quality content for an expected PAS_

Since we are a group of six, made 12 individual PAS to check this requirement. The aim of this exercise is to identify product/service opportunities and uncover users pain points by defining problem hypothesis, the current alternatives the users have and the solutions we propose.

The following table shows our twelve proposed PAS:

|  # | Member       | Problem | Alternatives | Solution |
|:--:|--------------|:--------|:-------------|:---------|
|  1 | Daniel       |         |              |          |
|  2 | Daniel       |         |              |          |
|  3 | Daniel       |         |              |          |
|  4 | Juan David   |         |              |          |
|  5 | Juan David   |         |              |          |
|  6 | Juan David   |         |              |          |
|  7 | Juan Esteban |Tutors waste significant academic time manually coordinating schedules through fragmented messaging apps, managing insecure/informal payments, and promoting their services across multiple social media channels.|Using WhatsApp groups or social media to find students, maintaining manual spreadsheets for tracking sessions, and handling payments via informal bank transfers or cash.|An integrated Tutor Management Dashboard that automates scheduling availability, centralizes student communication, and provides a secure, built-in payment gateway to eliminate the risks of informal financial transactions.|
|  8 | Juan Esteban |Academic environments often lack a formalized culture of peer-to-peer knowledge sharing, making it difficult for struggling students to identify who can help them without feeling like they are "interrupting" or "bothering" others.|Approaching random students in the computer labs or posting "shouting into the void" messages on social media, which often leads to slow or zero responses.|A voluntary skill publication system that signals a student's availability to help, this "lowers the barrier to entry" by creating a dedicated space where sharing knowledge is a part of the university tradition.|
|  9 | Juan Esteban |Students often struggle to find the specific technical documentation or the "right tool for the job" when working on complex academic projects, even when peers have already solved the same issue.|Students manually browse generic documentation sites, search through disorganized forum threads, or ask broad questions in large, noisy group chats (WhatsApp/Discord).|A centralized knowledge profile within the app where "experts" tag specific tools and libraries they have mastered, allowing students to filter peers by the exact tech stack or documentation version they need.|
| 10 | Enrique      |         |              |          |
| 11 | Enrique      |         |              |          |
| 12 | Enrique      |         |              |          |

# 4. Context Canvas
### 4.1 The design tool tailored to model the context of an app in mobile development
The context canvas enables us as a development team and design thinkers to have a high overview on the information, stakeholders, personas, backend services, constrains (technical and non technical), etc. around our solution. In other words, it enables us to view the context in which our solution would be deployed. In this regard, here we present our proposed context canvas:





This can also be found in this [link]()

# 5. Business questions
### 5.1 The questions that should be answered with the analytics engine

Business Questions or BQ for short are formally defined as "the list of questions that should be answered with the analytics engine. But they also represent important questions all of the stakeholders have, from the development team to the final users. In the course we consider five main types. 

Here we present the 10 Business Questions for our app. The type of questions follows the distribution provided in the deliverable document. A brief descripction of each question is provided in the description:

|  # | Type of BQ | Member                      | Business Question                                                                                                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                     |
|:--:|:----------:|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  1 |     T1     | Miguel                      | Which are the top 10 code locations where the app frequently crashed in the last week?                                                                             | This BQ is of interest to us (the developer team) since it will enable us to know which parts of the code are failing and directly affecting our users, so later we can work on fixing them.                                                                                                                                                                                                                                    |
|  2 |     T2     | Miguel                      | Which could be my ideal tutor based on my previous requests?                                                                                                       | This BQ is of interest directly to the students clients since it will show the ideal tutor based on previous sessions, recommendations and preferences. It aims to increase the user experience of the students that use our app.                                                                                                                                                                                               |
|  3 |     T2     | Miguel                      | Which is the soonest tutoring session that could interest me?                                                                                                      | This BQ aims to improve the student clients user experience, since it will show if any sessions of interest are open soon so a short-notice tutoring are possible. This will enable more tutoring sessions to be made within our app since cancelling sessions are possible..                                                                                                                                                   |
|  4 |     T2     | Miguel                      | Which recommended tutoring dates-hours should I open up for making more revenue as a tutor?                                                                        | This BQ focuses on the tutor clients user experience, since it will provide recommendations on particular dates (for example close to an exam-day) or hours (in the night there is more demand than in the morning for example) so tutors can optimize their tutoring sessions and their revenue within the app. This will promote the tutors user experience since they will feel supported by the suggestions within our app. |
|  5 |     T2     | Juan David                  | Which is the ideal study material that I should check out to boost my learning based on my past tutoring sessions?                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|  6 |     T3     | Juan David                  | What proportion of sessions are paid through the integrated payment gateway versus off-platform methods (cash, virtual wallets, bank transfers) on a weekly basis? |                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|  7 |     T3     | Daniel                      | Which functionalities use our student clients to search for a tutor in the last month?                                                                             |                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|  8 |     T3     | Daniel                      | Which functionalities spent our clients the most time in the last month?                                                                                           |                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|  9 |     T4     | Juan David, Daniel y Miguel | Which tutory-topic generate the most revenue in the last week?                                                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 10 |     T5     | Juan David, Daniel y Miguel | Which tutoring-subject has increased the most in demand in the last week?                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                 |

# 6. VD Map
### 6.1 The Visualization-data map
To make the VD Map artifact, we made a top-to-bottom process since we had already made the Business Questions we thought and designed how the data-flow could be to respond to each of the BQ proposed. The following figure shows the VD map proposed for our application. It is based on the 10 Business Questions proposed on last section. A full version on draw.io can be accessed via this [link.](https://drive.google.com/file/d/1pyzKOPbnsQ39mtNis1wemIZ4Ulntt6LJ/view?usp=sharing)

<img width="2334" height="auto" alt="VD map" src="https://github.com/user-attachments/assets/b497be0d-89fc-4d1a-9253-792b80221c07" />

> _All of the data sources are collected from user's usage / information input which will manage within our solution._
