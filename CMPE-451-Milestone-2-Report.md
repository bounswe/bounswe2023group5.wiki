# CMPE 451 Milestone 2 Report (Group 5)
### Contributors

- [Ali Başaran](https://github.com/bounswe/bounswe2023group5/wiki/Ali-Başaran)

- [Alperen Bırçak](https://github.com/bounswe/bounswe2023group5/wiki/Alperen-B%C4%B1r%C3%A7ak)

- [Arda Kabadayı](https://github.com/bounswe/bounswe2023group5/wiki/Arda-Kabaday%C4%B1)

- [Bilal Atım](https://github.com/bounswe/bounswe2023group5/wiki/Bilal-At%C4%B1m)

- [Can Uzduran](https://github.com/bounswe/bounswe2023group5/wiki/Can-Uzduran)

- [Çisel Zümbül](https://github.com/bounswe/bounswe2023group5/wiki/%C3%87isel-Z%C3%BCmb%C3%BCl)

- [Deniz Ünal](https://github.com/bounswe/bounswe2023group5/wiki/Deniz-%C3%9Cnal)

- [Ege Ekşi](https://github.com/bounswe/bounswe2023group5/wiki/Ege-Ek%C5%9Fi)

- [Halis Bal](https://github.com/bounswe/bounswe2023group5/wiki/Halis-Bal)

- [Harun Sami Çelik](https://github.com/bounswe/bounswe2023group5/wiki/Harun-Sami-%C3%87elik)

- [Mehmet Said Yolcu](https://github.com/bounswe/bounswe2023group5/wiki/Mehmet-Said-Yolcu)

- [Zeynep Baydemir](https://github.com/bounswe/bounswe2023group5/wiki/Zeynep-Baydemir)


# Table of contents

- [Table Of Contents](#table-of-contents)
- [1. Executive Summary](#1-executive-summary)
  - [1.1 Summary of the Project Status](#1-executive-summary)
- [2. Customer Feedback and Reflections](#2-customer-feedback-and-reflections)
- [3. Changes has made since Milestone 1 or planned for the future to improve the development.](#3-changes-has-made-since-milestone-1-or-planned-for-the-future-to-improve-the-development)
   - [3.1 General](#3-changes-has-made-since-milestone-1-or-planned-for-the-future-to-improve-the-development)
   - [3.2 Frontend](#3-changes-has-made-since-milestone-1-or-planned-for-the-future-to-improve-the-development)
   - [3.3 Backend](#3-changes-has-made-since-milestone-1-or-planned-for-the-future-to-improve-the-development)
   - [3.4 Mobile](#3-changes-has-made-since-milestone-1-or-planned-for-the-future-to-improve-the-development)
- [4. List and status of deliverables.](#4-List-and-Status-of-Deliverables)
- [5. Progress according to requirements](#5-progress-according-to-requirements)
- [6. API endpoints ](#6-requirements-addressed-in-this-milestone)
- [7. Generated unit test reports](#7-individual-contributions)
- [8. The general test plan for the project](#8-deliverables)
- [9. The status of the features in your software making use of the annotation technology.](#9-deliverables)
- [10. The general test plan for the project](#10-deliverables)
- [11. Plans for implementing functionalities associated with annotations.](#11-deliverables)

## 1. Executive Summary
### 1.1 Summary of the Project Status

   By our second milestone, we successfully implemented several essential features on our game review platform. Initially, we segregated our user base into two categories: basic users and administrators. Administrators possess the capability to create, update, and delete games. We introduced group forums and commenting functionalities, fostering a dynamic social environment where users engage in discussions about games.

   One of our pivotal features is the group creation tool, empowering users to form their own groups. Within these groups, members can communicate via dedicated group forums. Additionally, we implemented a voting mechanism for written comments, allowing users to sort comments based on their popularity through votes.

   Furthermore, administrators can boost user engagement by introducing tags and achievements for games, groups, and comments. Tags serve as an organizational tool, categorizing content and enabling users to efficiently filter their searches.

   The Achievement feature was designed to instill a sense of progress among users and enhance their interaction with the platform. To showcase these achievements, we developed individual profile pages for each user. Within these profiles, users can access information about their achievements, recent activities, and customize their usernames and profile photos.

   In summary, we've successfully achieved the envisioned stage of development for our platform.



## 2. Customer Feedback and Reflections

We listened to the feedback from Milestone 1 and improved our project. First, we added domain specific features to our app that were asked for. Now, our app has achievements that fits different games, making it more fun and personal for users. Also, we fixed the issue with colors not matching in our web and mobile apps. We've made the look more consistent and nice.

In Milestone 2, we continued to make progress on addressing customer feedback and enhancing our project based on the valuable input we received. Here is a summary of the feedback we received during our Milestone 2 presentation and our reflections on each point:

**Game Descriptions and User-Friendliness**

*Feedback*: One of the concerns raised was that for users who are not familiar with the games, obtaining information about them can be challenging. The feedback highlighted the need for improved game descriptions and richer content.

*Reflection*: We acknowledge this feedback and understand the importance of providing clear and informative game descriptions. In response, we will focus on enhancing our game descriptions to make them more comprehensive and user-friendly. This will help both new and experienced users to better understand the games available on our platform.

**User Game Creation**

*Feedback*: It was raised that currently, only admins have the capability to create games, and there was a question about why regular users are not allowed to create games.

*Reflection*: We have taken note of this feedback and will engage in a discussion with our stakeholders regarding the possibility of allowing regular users to create games. We will carefully assess the implications of such a feature and work towards a decision that aligns with our project goals and user needs.

**Avatar Implementation**

*Feedback*: There was a difference of opinion regarding the implementation of avatars, and it was suggested that a dedicated meeting should be held to address this matter.

*Reflection*: We understand that avatars are a topic of interest and contention among our stakeholders. To ensure a thorough discussion and consensus on this feature, we will schedule a dedicated meeting to explore the various perspectives and make an informed decision regarding the integration of avatars into our system.

In conclusion, Milestone 2 has been instrumental in addressing some of the feedback from our previous milestone and identifying new areas for improvement. We remain committed to refining our project based on customer feedback and continuously working towards a more robust and user-centric application. Customer feedback is very valuable to us, and we appreciate customer's ongoing support and collaboration as we strive to deliver an exceptional product.

## 3. Changes has made since Milestone 1 or planned for the future to improve the development.

### 3.1 General
- **Avatar Feature:**
We have realized that there is a difference in interpretation between our own understanding and Suzan Hoca's, regarding the avatar feature. Therefore, in the upcoming days, through discussions with Professor Suzan, we may change the avatar feature.

- **Admins capabilities:**
As we discussed in the second milestone presentation there may be some changes regarding to the capabilities of admin. For example 
in the future, game creation may not be limited just to admins; regular users could also have a capability to create games or do some other stuffs.

### 3.2 Frontend
- **Snapshot Test:**
In the future we want to add snapshot tests to ensure the consistency and robustness of our code. Basically snapshot tests are used for deciding whether the components are affected in the expected way or not from the changes in the code. With these addition we are expecting to find the UI error more easily.
- **UI Similarity with Mobile:**
After the first milestone we got a feedback from Suzan Hoca about the non-similarities between frontend and mobile UI. So according to that feedback, now before implementing a feature, we come together with mobile team and talk about the UI to be a consistency. Now our designs look more similar and coherent.
- **Considering the Reviews:**
After the first milestone we got a lot of reviews about the frontend part. Because we had a chance to see those reviews a little bit late(closer to milestone 2), we could not find a time to make some changes according to that. However, after the second milestone we are planning to make some changes especially for the register and login page. Also there may be some changes in the color of the UI.

### 3.3 Backend
- **Added CI/CD:**
Even though the implementation has started before the first milestone and the code was already written, the CI/CD only started functioning after first milestone. This made out deployment much more effective. As we didn't need as much time deploying changes manually to our AWS server, we had more time to write code. Also since it runs the unit tests while deploying we were able to be aware of the problems earlier and didn't require to run our unit tests by hand which also consumes time. In addition to that, CI/CD for backend also helped other teams. As we could deploy our changes to server earlier, they had more time to implement the front/mobile side of the functionalities we have implemented.
- **Convention of Populating Fields:**
We have started to populate the objects in our backends. This made it easier for front and mobile teams to access the fields of entities and accelerated their progress. It also helped us because before the milestone 1 we had to go back and change the api if some new feature needed a populated field which we didn't populate before. These changes consumed our time and sometimes broke the connections between backend and front/mobile, which resulted in a lot of bugs. By populating them initially, we no longer require to go back to API and make these changes that causes a lot of problems.
- **Increased Communication:**
We have started to communicate with other teams more actively before implementing our APIs to make sure everybody is on the same page. Previously we had some misunderstandings between some of our members which resulted in more work to do and features running late. Now we are more careful about details and we are making sure there will be no misunderstandings.

### 3.4 Mobile

- **Branch Naming Consistency:**
Aligned with the broader development team strategy, the mobile team has revised its branch naming conventions to foster synchronization across all teams. Now utilizing a format like "mobile/group-controller," this modification enhances clarity and coherence in collaborative development efforts.
- **Folder Structure Optimization:**
To streamline organization and enhance project maintainability, the mobile team has reconfigured the folder structure. Controllers are now consolidated within a dedicated folder. Furthermore, related files have been grouped together within specific folders, promoting a cohesive and accessible codebase. The placement of the utilities folder within another utilities folder ensures a more organized and hierarchical structure.
- **UI Harmony with Frontend:**
Recognizing the importance of a unified user experience, the mobile team has prioritized aligning the mobile UI with the frontend UI. This involves maintaining consistency in color schemes, button styles, font choices, and other visual elements.




## 4. List and Status of Deliverables
| Deliverable Name | Delivery Status | Due Date | Delivery Date |
| --- | --- | --- | --- |
| Project Plan | Delivered  | 01.12.2023 | 01.12.2023 |
| Summary of the project status| Delivered | 01.12.2023 | 01.12.2023 |
| Customer Feedback and Reflections| Delivered | 01.12.2023 | 01.12.2023 |
| Weekly Reports | Delivered | 01.12.2023 | 01.12.2023 |
| A Pre-Release Version of Software | Delivered | 27.11.2023 | 27.11.2023 |
| Changes has made since Milestone 1 or planned for the future to improve the development | Delivered | 01.12.2023 | 01.12.2023 |
| Progress According to Requirements |  Delivered | 01.12.2023 | 01.12.2023 |
| API Endpoints | Delivered | 01.12.2023 | 01.12.2023 |
| Generated Unit Test Reports | Delivered | 01.12.2023 | 01.12.2023 |
| General Test Plan for the Project | Delivered  | 01.12.2023 | 01.12.2023 |
| The status of the features in your software making use of the annotation technology | Delivered  | 01.12.2023 | 01.12.2023 |
| Your plans for implementing functionalities associated with annotations | Delivered  | 01.12.2023 | 01.12.2023 |
| Individual Contributions | Delivered | 01.12.2023 | 01.12.2023 |
| Milestone Review | Delivered | 01.12.2023 | 01.12.2023 |





## 5. Progress According to Requirements

Abbreviations:
+ NS: Not Started
+ IP: In Progress
+ C: Completed
+ IR: Irrelevant, meaning that this issue has no relevance with that part of the project (back-end, front-end, or mobile)


| Requirement No | Requirement Name | Back-End | Front-End | Mobile | Explanation |
| --- | --- | --- | --- | --- | --- |
|| Functional Requirements ||||
| 1.1 | User Requirements ||||
| 1.1.1 | Authentication ||||
| 1.1.1.1 | Sign up |C|C|C||
| 1.1.1.2 | Login |C|C|C||
| 1.1.1.3 | Sign Out | C | C | C ||
| 1.1.1.4 | Change Password | C | IP | IP ||
| 1.1.1.5 | Forgot Password | C | C | IP ||
| 1.1.1.6 | Delete Account | C | NS | IP ||
| 1.1.2 | Profile ||||
| 1.1.2.1 | Profile Page | C|C|C||
| 1.1.2.2 | Edit Photo, Name, Username | C | C | NS | Can edit photo and username |
| 1.1.2.3 | List the Game They Played | NS|NS|NS||
| 1.1.2.4 | Put a Link of Their Game Store Accounts | C | C| NS||
| 1.1.2.5 | Last Activities | C|C| IP||
| 1.1.2.6 | Achievements | C|C|IP||
| 1.1.2.7 | Gain Achievements | C | IR | IR ||
| 1.1.3 | Group |||||
| 1.1.3.1 | Group Creation | C | C| IP||
| 1.1.3.2 | Group Finding | C | C | IP ||
| 1.1.3.3 | Group Membership | C | C | IP | In mobile, list of groups can be viewed, but filtering functionality is not functional |
| 1.1.3.4 | Group Moderation | IP| C| IP| Moderator role is granted to the creator of group and moderators can ban users |
| 1.1.4 | Forum | ||||
| 1.1.4.1 | Forum Posting | C | C | IP | New posts can be create with necessary fields, posts can be voted in front-end and mobile , posts can be deleted and updated in front-end and for all actions back-end keep database updated accordingly |
| 1.1.4.2 | Forum Commenting | C | C| IP | Comments can be created and edited and deleted in front-end, back-end |
| 1.1.4.3 | Forum Search | C |C| IP | Posts can be filtered based on name, tags, and creation date in front-end using implemented endpoint in back-end |
| 1.1.4.4 | Forum Reporting | NS| NS| NS| |
| 1.1.4.5 | Forum Subscription | NS| NS| NS||
| 1.1.4.6 | Forum Moderation | IP | IP | NS | (For back-end and front-end) posts and comments can be deleted, and uses can be banned |
| 1.1.5 | Game Review ||||
| 1.1.5.1 | Reviews | C | C| IP| (For back-end and front-end) reviews can be created, edited, deleted and voted |
| 1.1.5.2 | Search | C | C | NS | |
| 1.1.5.3 | Sort | C | C | NS ||
| 1.1.6 | Promotion ||||
| 1.1.6.1 | Forum Promotion | NS | NS | NS ||
| 1.1.6.2 | Game Promotion | NS | NS | NS ||
| 1.1.7 | Games ||||
| 1.1.7.1 | Filtering Games by Tag | C | C | IP ||
| 1.1.7.2 | Searching Game by Name | C | C | IP ||
| 1.1.7.3 | Reporting Games | NS | IP | NS ||
| 1.1.7.4 | Achieve Game Specific Info | NS | NS | NS | |
| 1.1.7.5 | See Game-Related Achievements | C | C | IP | |
| 1.1.8 | Admins ||||
| 1.1.8.1 | Forum | C | C| IP ||
| 1.1.8.2 | Game Review | C | C | NS | (For front-end and back-end) Admins can delete reviews |
| 1.1.8.3 | Games | C | C | IP | Admins can create games and add tags to them |
| 1.1.8.4 | Tags | C | C | IP | |
| 1.2 | System Requirements  ||||
| 1.2.1 | Annotations | NS | NS | NS ||
| 1.2.2 | Group | C | C | IP | System keeps track of user's actions and makes sure that each group has a moderator |
| 1.2.3 | Recommendations | NS | NS | NS ||
|| Non-Functional Requirements ||||
| 2.1 | Privacy | IR | C | IP | (For mobile) platform follows the necessary rules and considers ethical concerns |
| 2.2 | Security | C | IR | IR ||
| 2.3 | Performance & Reliability | IP | IR | IR | Platform has a response time less than 2 seconds and its uptime is above the provided limit |
| 2.4 | Portability | C | C | C | |
| 2.5 | Accessibility | C | C | C ||
| 2.6 | Standards | NS | NS | NS ||





### 8. General Test Plan For The Project

#### 8.1 Backend
The testing plan for the backend part of the project involves different tests to make sure functionality and reliability of the project. JUnit is used for checking individual parts, which means each piece of the project is tested by itself to ensure it performs the way it's supposed to. These tests cover a wide range of scenarios and ensure that each service method behaves as expected under the various inputs provided. Additionally, we use mock data to create pretend information, allowing us to simulate various situations and conditions in unit tests. This helps us see how our project handles different scenarios, ensuring it responds appropriately even before real data is involved. Using mock data also prevents changes to normal data for testing. Postman and Swagger are used to test how different parts of our project communicate with each other. It helps us make sure that data flows smoothly between components, and our API functions correctly. Also, our testing practices extend to database interactions. This involves the execution of tests to confirm that any changes made through the application are accurately reflected in the database, thus preserving data integrity. To further enhance our development process, we actively seek and incorporate feedback from the front-end and mobile teams. This iterative feedback loop allows us to adapt and refine our implementation of endpoints and service methods, ensuring that our backend code remains responsive to the evolving needs and expectations of our collaborative development environment.



### 9. The status of the features in your software making use of the annotation technology.
As of now, unfortunately we don’t have any feature that is making use of the annotations. Despite assigning research tasks on annotations to a couple of teammates for last two weeks, we couldn’t find time to delve deeper on the subject. This was mainly due to our focus on developing the core functionalities of the platform.

### 10. Your plans for implementing functionalities associated with annotations 
Regarding our plans for implementing functionalities associated with annotations, our first step involves dedicating time to understand annotations. We’re going to achieve this by studying the Web Annotation Data Model and reviewing relevant examples. Once we are comfortable with the annotations and we can agree upon a common approach we’re going to proceed with their implementation and integration into both our games and posts. Later we can utilize these annotations to strengthen links between different games, calculating similarities.

## 11. Individual Contributions

- [Ali Başaran](https://github.com/bounswe/bounswe2023group5/wiki/Contributions-of-Ali-Başaran-‐-451-Milestone-2)

- [Alperen Bırçak]()

- [Arda Kabadayı](https://github.com/bounswe/bounswe2023group5/wiki/Contributions-of-Arda-Kabaday%C4%B1-%E2%80%90-451-Milestone-2)

- [Bilal Atım](https://github.com/bounswe/bounswe2023group5/wiki/Contributions-of-Bilal-At%C4%B1m-%E2%80%90-451-Milestone-2)

- [Can Uzduran]()

- [Çisel Zümbül](https://github.com/bounswe/bounswe2023group5/wiki/Contributions-of-%C3%87isel-Z%C3%BCmb%C3%BCl-%E2%80%90-451-Milestone-2)

- [Deniz Ünal]()

- [Ege Ekşi]()

- [Halis Bal](https://github.com/bounswe/bounswe2023group5/wiki/Contributions-of-Halis-Bal-451)

- [Harun Sami Çelik]()

- [Mehmet Said Yolcu]()

- [Zeynep Baydemir](https://github.com/bounswe/bounswe2023group5/wiki/Zeynep-Baydemir-Individual-Contributions-%E2%80%90-451-Milestone-2)

## 8. Deliverables
### 8.1 Requirements
#### 8.1.1 Software Requirement Specification
- [Requirements](https://github.com/bounswe/bounswe2023group5/wiki/Requirements)

#### 8.1.2 Mockups
- [Authentication Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Authentication-Mock-Up)
- [Forum Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Forum-Mockup)
- [Game Reviews Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Game-Reviews-Mockup)
- [Games Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Games-Page)
- [Group Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Group-Pages)
- [Home Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Home-Page)
- [Profile Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Profile-Page-Mockup)

#### 8.1.3 Scenarios
- [Sign Up Scenario](https://github.com/bounswe/bounswe2023group5/wiki/Unregistered-User-Scenario:-Sign-Up)
- [Browsing Game Scenario](https://github.com/bounswe/bounswe2023group5/wiki/Unregistered-User-Scenario:-Search-for-a-Game-and-Browse-the-Game-Forum)
- [Create Post Scenario](https://github.com/bounswe/bounswe2023group5/wiki/Registered-User-Scenario:-Create-Post-in-a-Game-Forum)
- [Searching and Joining Group Scenario](https://github.com/bounswe/bounswe2023group5/wiki/Registered-User-Scenerio:-Search-For-Groups-and-Join-A-Group)

### 8.2 Software design documents in UML

- [Use Case Diagrams](https://github.com/bounswe/bounswe2023group5/wiki/Use-Case-Diagram)
- [Sequence Diagrams](https://github.com/bounswe/bounswe2023group5/wiki/Sequence-Diagram) 
- [Class Diagrams](https://github.com/bounswe/bounswe2023group5/wiki/Class-Diagram)

### 8.3 Project plan, RAM and Communication Plan
- [Project Plan](https://github.com/orgs/bounswe/projects/21)
- [RAM](https://github.com/bounswe/bounswe2023group5/wiki/RAM)
- [Communication Plan](https://github.com/bounswe/bounswe2023group5/wiki/Communication-Plan)

### 8.4 Weekly Reports and Additional Meeting Notes
- [Weekly Reports](https://github.com/bounswe/bounswe2023group5/tree/main/reports)
- [Meeting 1](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%231-Notes-08.10.2023)

### 8.5 Pre-Release of Software 
- [Release](https://github.com/bounswe/bounswe2023group5/releases/tag/customer-milestone-2)


