# Design Process
# Summary
## [Conference poster & Promotional Material](ass)
## Problem Space
In a multicultural campus, international students often study alone. Due to differences in language, culture and background, these students may feel isolated and find it difficult to connect with others. Although the school tries its best to organize activities to promote communication, the effect is limited due to academic pressure and personality differences.

## Challenges
Different cultures have different interests and activities, and it may be difficult to find like-minded classmates.
Some activities that require the participation of multiple people (such as basketball) are difficult for independent students to join.
Cultural shock may lead to social isolation and affect students' university experience.

## Solution
### We designed a social software for UQ university students, aiming to:
1.Participate in activities based on interests: Users can participate in various activities based on their interests and hobbies, and meet new friends through activities.

2.Users can use the map to navigate to the event, and can share QR codes to invite people nearby to participate in the event.

3.Multi-language support: Add a translation system to help users from different cultural backgrounds understand the details of the event and reduce communication barriers.

## Project Division
### Johnny (Team Leader):
Organize team meetings and coordinate project progress.
Lead product concept discussions and design questionnaires.

### Zijian (User Research and Design Assistance):
Lead user interviews and observations to gain in-depth understanding of needs in a multicultural context.
Assist the design team to ensure that the design meets user needs.

### Liangkai (Design Leader):
Responsible for overall design and prototype development.
Work closely with Zijian to optimize the design based on user feedback.

### Kaixiang (Development Leader):
Responsible for technical development and ensure core functionality is achieved.
Work with Haoxuan and Zijian to ensure consistency between design and development.

### Haoxuan (Development Assistance):
Assist with front-end and back-end development work, learn and improve technical capabilities.

## Design process
### 1. Problem discovery and demand collection
User research: Through questionnaires and interviews, we found that international students are eager to expand their social circles on campus, but they cannot find suitable social opportunities due to cultural differences and language barriers. We will focus on helping students overcome these obstacles and find common interests and activities.

Scenario analysis: Observe students' social activities on campus to understand their current social methods and their needs for event organization. Find that it is difficult to find friends with the same interests, they cannot participate in activities, and there are no easy tools to find activities.

### 2. Prototype design and testing
1) Initial concept: We used modao to design our prototype and planned the main functions, including: activity discovery, interest matching, real-time location display, profile, etc. The focus is on connecting users through interests and activities.

2) User testing and feedback: Invite students to experience the prototype and collect feedback. Students expressed positive interest in real-time activity display and QRcode, but hope that the interface will be more intuitive and have more options to control privacy. In the initial test, users reported that the page for creating an event was lost and found that they could only log in but not log out.

### 3. Testing Methods
Our design process follows the framework of "Mobile Experience Design for Co-location Interaction". This framework mainly guides the mobile interaction design in the co-location scenario from four perspectives: social, technical, spatial and temporal.
![Designing Mobile Experiences for Collocated Interaction](https://github.com/NarIyirm/DECO3500/blob/main/images/%E6%88%AA%E5%B1%8F2024-10-09%20%E4%B8%8B%E5%8D%883.11.39.png?raw=true)

### 4. Iterative design and functional improvement
Interface improvement: Based on feedback, we optimized the user interface to make it more friendly and intuitive, adding icons, labels and concise interaction processes. And fixed the problem of missing event creation page.

Add diversified interaction methods: enrich the interaction methods, add voice, emoticons, etc. to adapt to the communication habits of different users.

Privacy and notification: Improve user privacy settings, users can choose when to share location information and whether to display their own information; add notification function to remind users of unread messages and activities that are about to start or end.

### 5. Technical implementation and testing
Technical development:
In our project, we chose to use Nuxt.js as the core technical framework. Nuxt is a server-side rendering (SSR) framework based on Vue.js. It not only supports single-page applications (SPA), but also provides us with more powerful server-side rendering functions and the ability to build static sites.

Implementation of core functions

leafletAPI: used to implement the map guidance function to ensure that users can view the event location and navigate to the location.

QR Code generation library: used to generate QR codes for activities, so that users can quickly join the event by scanning the QR code.

User experience testing: Conduct multiple tests to ensure that the function works properly and meets user needs. During the test, users wanted to see online friend status, personalized activity recommendations, and unread message reminders when offline, so we optimized the functions accordingly.

The final prototype design reflects the improvements after user testing feedback, including a more user-friendly interface, personalized activity recommendations, and rich interaction methods.

### 6. Iteration and continuous improvement
Limitations and challenges: In the early version, problems such as the inability to add activities, unread message reminders were not intuitive enough, and privacy settings were incomplete were pointed out in user testing and improved in subsequent iterations.

Theory and improvement: By referring to social exchange theory and multicultural communication theory, we ensured that the application design can not only promote interaction between students, but also accommodate the needs of users from different cultural backgrounds.

### 7.Ethical Hierarchy of Needs
[Ethical Hierarchy of Needs](EC)