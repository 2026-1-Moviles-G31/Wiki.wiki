# 1. Value proposition

> _Based on the work made in Sprint 1 deliverable_

Here we present the **value proposition** both for university students and tutors (our two main types of users).

For university students who get stuck on complex coursework and can't find timely, relevant help our app connects them directly with high-performing peers who have mastered those exact subjects right within their own university. Unlike generic forums, YouTube tutorials, or overloaded office hours, our platform matches students with vetted, reviewed tutors from their academic environment who truly understand the material, offering flexible scheduling, transparent pricing, and both online and in-person sessions. Experienced students, in turn, gain a structured way to monetize their knowledge and build a teaching reputation among their peers

# 2. Smart and CAS features to generate value

That last paragraph was the value proposition for our solution. However, we can complement it with the value that the smart features and CAS features provide to the app.

The smart features that aim to answer Type 2 Business Questions (BQs) are helpful for generating value, since these features improve the user experience (UX) and the quality of our product for our customers. Therefore, we can expect that, with a better product, more people will use our app and actively spend money on it.

For example, with the business question “Which is my ideal tutor based on my tutoring records?”, the system can analyze previous tutoring sessions, subjects studied, and tutor ratings to recommend the most suitable tutor for the student. By reducing the effort required to search for a tutor, the application makes it easier for students to schedule a tutoring session and therefore facilitates the payment of the tutoring fee.

<p align="center">
<img width="265" height="655" alt="image" src="https://github.com/user-attachments/assets/b4e081b8-cede-44c9-bf33-aacfcb782cf3" />
</p>

Smart feature that recommends an ideal tutor to the student based on previous tutoring activity and subject preferences.

On the other hand, the smart features that solve Type 4 BQs are useful for understanding how the platform generates revenue and for making strategic decisions that increase it.

For example, the question “Which tutoring topic generated the most revenue in the last week?” allows the platform to analyze tutoring demand, session frequency, and earnings. This information can then be used to guide platform decisions such as advertising specific subjects, encouraging tutors to offer sessions in high-demand topics, or highlighting those areas to students searching for help.

<p align="center">
<img width="262" height="auto" alt="image" src="https://github.com/user-attachments/assets/b779e383-0fd5-4d62-9a62-5e1bc8a28fab" />
</p>

This screenshot shows an example of this smart recommendation feature, where the system highlights the student's ideal tutor based on relevant data.

Taken together, both types of smart features create a compounding value loop: better matching and scheduling experiences attract and retain more users, while revenue and behavioral analytics allow the platform to continuously refine its offering and direct supply where demand is highest.

This is particularly powerful in the university context, where academic demand is highly predictable and cyclical — tied to course schedules, exam periods, and enrollment patterns. Because of this, data-driven decisions can be made with a relatively high degree of reliability.

Rather than relying on generic, static tools, the platform becomes a continuously improving and self-optimizing ecosystem that grows smarter the more it is used. This represents a strong competitive advantage compared to alternatives such as discussion forums, YouTube videos, or traditional office hours.

Context Aware System (CAS) features

On the other hand, Context Aware Systems (CAS) features generate value by allowing the platform to adapt its behavior according to the user's context. Instead of offering the same experience to everyone, the application can provide more relevant recommendations based on factors such as time, availability, location, and academic needs.

For example, the system can suggest tutoring opportunities during high-demand periods, highlight tutoring slots where demand is high, and allow tutors to easily configure their availability schedule.

<p align="center">
<img width="263" height="764" alt="image" src="https://github.com/user-attachments/assets/bb50d06a-a660-41ae-a1c1-ee6365712d20" />
</p>

This screenshot shows how the system identifies high-demand time slots and encourages tutors to add availability during those periods, which increases the likelihood that students will find help exactly when they need it.

Additionally, CAS features enable the platform to provide contextual notifications, such as reminders for upcoming sessions or suggestions to open tutoring slots during peak academic demand (for example, before exams).

By making the experience more personalized, adaptive, and timely, CAS improves usability, increases user engagement, and ultimately leads to more tutoring sessions being scheduled, which directly contributes to the platform's revenue generation.





# 3. UI/UX aspects

## 3.1 Colour pallete

The chosen palette which has the main colors: ![#1C2340](https://placehold.co/20x20/1C2340/1C2340.png) `#1C2340` Navy Blue, ![#FFFFFF](https://placehold.co/20x20/FFFFFF/FFFFFF.png) `#FFFFFF` White, and ![#FFD952](https://placehold.co/20x20/FFD952/FFD952.png) `#FFD952` Accent Yellow  are aligned with the platform's value proposition of academic trust, peer connection, and opportunity. 

![#1C2340](https://placehold.co/20x20/1C2340/1C2340.png) `#1C2340` Navy Blue serves as the dominant color, conveying the authority, credibility, and intellectual seriousness that students expect from a university-grade platform — it reinforces the idea that tutors are vetted, high-performing peers rather than anonymous strangers, addressing the trust gap that makes generic forums and YouTube tutorials fall short. 

![#FFFFFF](https://placehold.co/20x20/FFFFFF/FFFFFF.png) `#FFFFFF` White provides the clarity and breathing room essential for a tool that students will use under academic pressure, ensuring that tutor profiles, scheduling options, and pricing information are immediately legible and cognitively easy to process. 

![#FFD952](https://placehold.co/20x20/FFD952/FFD952.png) `#FFD952` Accent Yellow introduces the energy, optimism, and approachability that distinguish this platform from cold, institutional alternatives like office hours — it signals opportunity and reward, resonating with both students seeking a breakthrough moment and experienced peers looking to monetize their knowledge and build a reputation. Together, the high-contrast combination of deep navy and white ensures strong accessibility and readability across mobile screens, while the yellow accent draws attention to key actions like booking a session or becoming a tutor, creating a visual hierarchy that supports the platform's dual-sided nature. This palette feels simultaneously academic and approachable, which is precisely the balance needed to build trust with a university audience while standing out from generic, corporate-looking EdTech tools.

An evidence of this color palette in action can be found in the following views of the prototype:

<p align="center">
<img width="586" height="auto" alt="image" src="https://github.com/user-attachments/assets/344c7d04-4e38-4d3d-be26-06a9213c9b3e" />
</p>







## 3.2 Fonts

#### Font 1: Montserrat (Headings)

We chose this font because it conveys technical precision and organization, and for a tutoring app we want it to feel profesional and reliable, and this font with its highly geometric and structural design we can achieve this goal, we are gonna use this structure:

* **App Title and H1**: Montserrat Bold (700). This gives the app a strong, confident brand identity at the very top of the screen.
* **Headers and H2:** Montserrat SemiBold (600). It clearly separates different sections of a screen without overpowering the main title.
* **Card Titles:** Montserrat Medium (500)

#### Font 2: Roboto (Body)

We chose this font because it's the standard font for android , what we get with this font is a intuitive feeling, we reduce the cognitive load because our user's eyes are already accustomed to this font. Finally, google specifically engineered this font for max readability on high resolution mobile screens.

* **Buttons and Actions:** Roboto Medium (500). Using a medium weight for buttons ensures they look clickable and stand out from normal text.
* **Primary Body Text:** Roboto Regular (400). This is the most readable weight for long paragraphs.
* **Secondary Text and Metadata: Roboto Light (300). This establishes hierarchy by fading less important information slightly into the background.

<div align="center"> 
<img width="278" height="777" alt="image" src="https://github.com/user-attachments/assets/3adbae08-fd46-4c07-8ecb-554d26172185" />
<img width="279" height="647" alt="image" src="https://github.com/user-attachments/assets/838d9f0e-dec7-4b56-8d07-6712a1327b0f" />
</div>


</p>


##  3.3 Icons

| name | functionality | icon image |
| :--- | :--- | :---: |
| Magnifying Glass (Explore/Search) | Find new tutors or subjects. | <img width="102" height="106" src="https://github.com/user-attachments/assets/f8b44aaa-a57c-4da5-acd0-88d15694d5ff"> |
| Calendar | View upcoming, pending, or past tutoring appointments. | <img width="117" height="94" alt="image" src="https://github.com/user-attachments/assets/5891866a-6116-498f-a150-50592d22a085" /> |
| Message Bubble| Access direct chats between students and tutors. | <img width="130" height="88" alt="image" src="https://github.com/user-attachments/assets/19c5bf3e-2ec6-4632-ba16-6b7238c5402f" />|
| User Silhouette (Profile)| Manage personal account details, earnings (for tutors), and settings. | <img width="128" height="98" alt="image" src="https://github.com/user-attachments/assets/d2a215ea-09fa-4de4-a0e4-bdc7437d482a" />|
| Grid/Squares (Availability)| Specifically for tutors to manage their open time slots. | <img width="145" height="92" alt="image" src="https://github.com/user-attachments/assets/e0464359-62d9-4840-8c14-72b227136e6a" />|
| Chevron Left (<)| The standard "Back" button to return to the previous screen. | <img width="67" height="77" alt="image" src="https://github.com/user-attachments/assets/d90a6b86-0655-491e-b6bc-3be88e271828" />|
| Bell | Notifications for new messages, booking, confirmations, or reminders. | <img width="110" height="97" alt="image" src="https://github.com/user-attachments/assets/55b7e4cf-91ac-4784-a356-355cc3c7b902" />|
| Heart (Outline/Filled) | Located on the tutor profile page to "Favorite" or save a specific tutor for later. | <img width="126" height="100" alt="image" src="https://github.com/user-attachments/assets/ed0a533e-89d8-43bc-8789-9968a2752ad1" />|
| Video Camera | Found in the chat header to initiate a virtual/video tutoring session. |<img width="110" height="103" alt="image" src="https://github.com/user-attachments/assets/fe9cde30-1bca-4dd2-822f-f0fce68f5ab4" />|
| Three Dots (Vertical/Horizontal) | "More options" menu for additional settings or reporting. |<img width="148" height="122" alt="image" src="https://github.com/user-attachments/assets/7f790ad8-59c0-4a17-bd7c-5465cf496099" />|
| Clock | Indicates time-related information, such as session duration or "Recent" history. |<img width="179" height="186" alt="image" src="https://github.com/user-attachments/assets/53f9c8ab-5546-43f4-bad0-799d5cf55a3b" />|
| Wallet  | Represents "Total Earnings" for tutors or "Payment Methods" for students. |<img width="114" height="113" alt="image" src="https://github.com/user-attachments/assets/4b39f570-a091-4282-b83d-50569f85426c" />|
| Star  | Represents user ratings and reviews. |<img width="174" height="94" alt="image" src="https://github.com/user-attachments/assets/2b9a003c-8605-4a3e-b73f-1385a5deac52" />|
| Location Pin  | Used to toggle between "Virtual" or "In-Person" session locations. |<img width="94" height="110" alt="image" src="https://github.com/user-attachments/assets/530ab62c-6842-496f-9800-6bf7acefeed7" />|
| Paperclip/Upload Arrow:   | Found in the tutor application to indicate where to upload transcripts or documents. |<img width="108" height="113" alt="image" src="https://github.com/user-attachments/assets/002291b5-1531-411e-900a-6de69dd6443c" />|
| Plus (+)   | Used to add a new time slot or a new payment method. |<img width="111" height="110" alt="image" src="https://github.com/user-attachments/assets/440a9e99-c4c3-47f3-964f-77e2afa47698" />|
| Upload   | This is a drag-and-drop or clickable zone used for submitting documents, such as transcripts or identification. |<img width="261" height="102" alt="image" src="https://github.com/user-attachments/assets/c4313fb1-d0c4-452d-b380-274094be3070" />|
| Log-out   | Used to securely exit the current user session and return to the login screen. |<img width="159" height="56" alt="image" src="https://github.com/user-attachments/assets/bdbd49af-bacb-4768-b250-fbe5b918cfb9" />|
| Tutor degree   | Represents academic qualifications, university affiliations, or the "Expertise" section of a tutor's profile. |<img width="143" height="144" alt="image" src="https://github.com/user-attachments/assets/74efaf3d-370a-4098-b934-4232e60f42e5" />|
| Statistics   | Used to display financial data, such as total earnings for a tutor or payment methods for a student. |<img width="150" height="141" alt="image" src="https://github.com/user-attachments/assets/bee1e923-4f56-42db-bc3c-e65f8f11cc95" />|
| Review Management   | Leads to the section where users can view feedback, manage reviews they have received, or write new reviews for others. |<img width="136" height="140" alt="image" src="https://github.com/user-attachments/assets/732baca7-b644-45fd-870e-334a3f1b9a21" />|
| Green Checkmark Badge  | Located on tutor profile pictures to indicate a tutor status. |<img width="308" height="89" alt="image" src="https://github.com/user-attachments/assets/ecbfe7c1-e5e5-4ce2-80df-577ca931e8b4" />|
| Pencil  | The universal sign for "Edit Profile" or "Edit Meeting." |<img width="73" height="78" alt="image" src="https://github.com/user-attachments/assets/010bae9f-d704-48df-991e-9038355aa29d" />|


















<div align="center">
<img width="114" height="113" alt="image" src="https://github.com/user-attachments/assets/27ca0a19-0b57-45a7-a3f7-482c7612aad1" />
</div>
  
Wallet / Dollar Sign: Represents "Total Earnings" for tutors or "Payment Methods" for students.

<div align="center">
<img width="174" height="94" alt="image" src="https://github.com/user-attachments/assets/664b74c9-ab08-4231-ad10-d1ea0e8b125a" />
</div>
 
Star: Represents user ratings and reviews.

<div align="center">
<img width="94" height="110" alt="image" src="https://github.com/user-attachments/assets/5aaf9bfe-0a15-4a1e-a03a-8686a167ead9" />
</div>
 
Location Pin: Used to toggle between "Virtual" or "In-Person" session locations.

<div align="center">
<img width="108" height="113" alt="image" src="https://github.com/user-attachments/assets/bbbaa746-948c-4157-aba5-dc9fa7a4772e" />
</div>
  
Paperclip/Upload Arrow: Found in the tutor application to indicate where to upload transcripts or documents.
 
Toggle Switches: Used in "Schedule Availability" to turn specific time slots on or off.
 
Plus (+): Used to add a new time slot or a new payment method.

Help:

 
Upload: This is a drag-and-drop or clickable zone used for submitting documents, such as transcripts or identification.
 
Log-out: Used to securely exit the current user session and return to the login screen.
 
Tutor degree: Represents academic qualifications, university affiliations, or the "Expertise" section of a tutor's profile.
 
Statistics: Used to display financial data, such as total earnings for a tutor or payment methods for a student.
 
Review Management: Leads to the section where users can view feedback, manage reviews they have received, or write new reviews for others.

4. Special Status Indicators
These are often smaller icons layered over other elements:
 
Green Checkmark Badge: Located on tutor profile pictures to indicate a tututor status.

Trash Can: Usually found next to scheduled slots to delete or cancel an entry.

Pencil: The universal sign for "Edit Profile" or "Edit Meeting."




## 3.4 Images and Ilustrations

Throughout the mock-up, several images can be observed, all serving the same purpose. The following views illustrate this:

<p align="center">
<img width="268" height="794" alt="Screenshot 2026-03-06 at 19 12 57" src="https://github.com/user-attachments/assets/9b2ddda9-ea35-422c-aa7a-77153f6a1273" />  <img width="276" height="669" alt="Screenshot 2026-03-06 at 19 13 33" src="https://github.com/user-attachments/assets/eefd8e26-0d7d-486e-b371-55be09334ae7" />

</p>

As can be observed, the images shown are profile pictures of the different tutors and students.

This decision was made because:
1. It humanizes the app experience by letting users see real people offering and using the service. 
2. It builds trust by showing students that tutors are real people, which helps them feel more comfortable paying for the service.
3. It helps users recognize each other faster. For example, students can identify tutors from previous sessions, or from their favorite tutors list; and tutors can recognize students and recall where they left off in the last session.

## 3.5 UI protype

The prototype was designed to provide a clear and seamless experience for both students and tutors when interacting with the platform. From the moment users open the application, the interface guides them toward the platform's primary goal: connecting students with tutors and allowing them to easily schedule tutoring sessions. The design is structured to simplify the search process, enabling users to explore tutor information, such as subjects, qualifications, and prices, without having to open multiple screens.

Once a student selects a tutor, the prototype presents a detailed profile containing all the information needed to make an informed decision. This includes the tutor's subjects, academic background, previous sessions, and hourly rate. The purpose of this screen is to build trust and help students feel confident before proceeding with the booking. From here, a clear action button allows the student to initiate the booking process. The booking flow is designed as a step-by-step sequence where users choose a date, select an available time slot, and specify whether the session will be virtual or in person. Each step focuses on a single decision so users can move through the process without feeling overwhelmed.

After selecting the session details, the prototype guides users to a payment screen where they can review all the information before confirming the booking. This structured flow, from tutor discovery to booking confirmation, aims to minimize friction and allow users to complete the entire process quickly.

Once sessions are scheduled, students can manage them through the sessions screen, which displays both upcoming and past appointments. The interface also offers actions that adapt to the session's status, allowing users to join a meeting, view more details, or cancel a request when necessary.

The tutor experience follows a similar structure but focuses on helping tutors manage their activity efficiently. After being approved in the application process, tutors access a dashboard that displays their upcoming sessions and schedule. From there, they can manage their availability by activating or deactivating time slots, allowing them to control when students can book sessions. On the day of a tutoring session, tutors can quickly access their scheduled appointments and start the session directly from the interface.

Below are some examples of views developed in this case focused on the session history for student and tutor.

<div align="center"> 

<img width="30%" alt="image" src="https://github.com/user-attachments/assets/67a1824f-61c5-4c5a-9484-a3597f3dfb0f" />
<img width="25%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e80aa50e-6bb6-41df-80ad-4d5440b95c53" />

</div>

In this case, the views allow users to observe the upcoming sessions and the history of sessions completed by a student. The second view, which corresponds to the tutor, presents the tutor with the upcoming sessions they will conduct along with a brief description of each one.

Below is the link to view the prototype designed for our project: https://www.figma.com/design/LKVOAXgbw6h20Icsxfpng8/Tutoring-App?node-id=0-1&t=jLz2gzvKgy1Oqy8t-0

To visualize the flows implemented in the prototype and evaluate the user experience, it is necessary to click the Play button located in the top-right corner. Two flows are available: the first focuses on the student experience, and the second focuses on the tutor experience.

## 3.6 Navigational patterns

The application follows common mobile navigation patterns to ensure a simple and intuitive user experience. The main navigation mechanism is a bottom navigation bar, which allows users to quickly access the core sections of the platform: Explore, Sessions, Messages, and Profile. This pattern is widely used in mobile apps and reduces the learning curve for new users.

Within each section, the app uses hierarchical navigation. For example, a student can move from the tutor list to a tutor profile and then to the booking screen. This structure allows users to progressively access more detailed information without overwhelming them.

The interface also incorporates contextual actions, such as the “Book Session” button in tutor profiles or the “Start Session” button in upcoming sessions. These actions guide users toward the main goal of the platform: scheduling and attending tutoring sessions.

The Profile section is an example of how hierarchical navigation and contextual actions are combined. From this screen, users can access several sub-sections such as account information, payment methods, notification settings, and help options. Each option leads to a more specific configuration page, allowing users to manage their personal information and preferences without cluttering the main interface.

<div align="center"> <img width="380" height="833" alt="image" src="https://github.com/user-attachments/assets/9ba98df4-1a00-47d3-b4f8-6b2234abdb3a" />
 </div>

Example of the student profile screen, where the bottom navigation bar provides access to the main sections of the platform while the list items enable hierarchical navigation to account-related settings.

Similarly, tutors have their own profile management screen, which allows them to manage their tutoring activity, including editing their profile, reviewing statistics, managing reviews, and adjusting payment settings. This screen illustrates how navigation elements are adapted depending on the user role while maintaining the same structural pattern.

<div align="center"> 
<img width="265" height="752" alt="image" src="https://github.com/user-attachments/assets/690c91dd-a3f1-4731-94ca-4032f5bcc6ab" />
 </div>

Example of the tutor profile management screen, where hierarchical navigation allows tutors to access different management tools such as statistics, reviews, and profile settings.

Finally, back navigation and clear visual hierarchy help users easily return to previous screens and understand where they are in the application. Together, these patterns create a predictable and efficient navigation flow that supports the core functionality of the tutoring platform.