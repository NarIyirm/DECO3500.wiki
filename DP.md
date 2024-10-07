# Design Process
# Summary
## Problem Space
In a multicultural campus, international students often study alone. Due to differences in language, culture and background, these students may feel isolated and find it difficult to connect with others. Although the school tries its best to organize activities to promote communication, the effect is limited due to academic pressure and personality differences.

## Challenges
Different cultures have different interests and activities, and it may be difficult to find like-minded classmates.
Some activities that require the participation of multiple people (such as basketball) are difficult for independent students to join.
Cultural shock may lead to social isolation and affect students' university experience.

## Solution
### We designed a social software for UQ university students, aiming to:
1.Participate in activities based on interests: Users can participate in various activities based on their interests and hobbies, and meet new friends through activities.

2.Real-time location display of nearby activities: Using real-time location information, it shows the activities happening near the user, which is convenient for immediate participation.

3.Multi-language support: Add a translation system to help users from different cultural backgrounds understand the details of the event and reduce communication barriers.

## Design process (based on the "Mobile Experience Design for Co-location Interaction" framework)
Our design process follows the "Mobile Experience Design for Co-location Interaction" framework. This framework mainly guides the design of mobile interactions in co-location scenarios from four perspectives: social, technical, spatial and temporal.

### 1. Social perspective
### Understanding social interaction
### User research:
Observation and interviews: We observed the activity patterns of students on campus and interviewed international students to understand their social challenges.

Key findings: International students want to interact face-to-face in more diverse ways, but lack platforms to promote offline social interaction.
### Design solution
Diverse interaction methods:
The application provides multiple communication methods such as voice, text, and emoticons to meet users' communication needs.
Testing feedback: Testers suggested adding more interaction methods, and we enriched the functions accordingly.

Activity diversity and flexibility:
Users can create and join a variety of activities to meet different interests.
User testing insights: In early testing, users could not add activities; we immediately improved and added this function.

Interest tags and profiles:
Users can find like-minded friends by selecting interest tags and completing their profiles.
Feedback improvement: Testers suggested showing online status, so we added a label to show whether friends are online.

Scan QR code to quickly add friends:
Scanning QR code can quickly add friends and simplify the social process.
Positive feedback: Testers generally think that the QR code function is interesting and practical.

### 2. Technical perspective

Ensure the efficiency of technical implementation

Information synchronization:
Realize the real-time chat function between users to ensure smooth communication.
Problem solving: Users reported that they could not log out, and we later added the logout function to improve the user experience.

Information notification:
When the event that the user signed up for is about to start, the user will be reminded through private messages.
Optimization suggestions: Testers suggested reminding users when the event is about to end, so we adjusted the notification function accordingly.

Privacy settings:
Users can freely set the display of personal information and hide information that they do not want to make public.
Response to user concerns: Testers hope to be able to hide personal information, so we have improved the privacy settings accordingly.

### 3. Spatial perspective
Use location-based features

Location-based nearby activities:
The application displays nearby activities based on the user's current location, making it convenient for users to join immediately.
Improved navigation: Some users did not understand the icons in the bottom navigation bar; we updated them accordingly and added clear labels.

Dynamic event display:
As users move around campus, the event list will also update in real time to show nearby events.

Future considerations: We are considering adding an "event check-in" feature to increase user engagement.
### 4. Time perspective
Manage time-sensitive interactions

Real-time information:
Events and messages in the app are updated in real time to ensure that users are always informed of the latest developments.

Unread message reminder:
Users want to be reminded of unread messages when they are offline.
Solution: Keep messages in the chat box and display them with unread marks.

Event timeline:
Events are marked with the release time and set a time limit to ensure the timeliness of event information.

Automatically delete expired events:
After the event ends, the event post will be automatically deleted to keep the content fresh.