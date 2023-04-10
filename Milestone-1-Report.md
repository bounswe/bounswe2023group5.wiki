<h1>CMPE 352 Milestone Report 1 (Group 5)</h1>
<h3>Contributors</h3>
<ul>
<li>Ali Başaran</li>
<li>Alperen Bırçak</li>
<li>Arda Kabadayı</li>
<li>Bilal Atım</li>
<li>Can Uzduran</li>
<li>Çisel Zümbül</li>
<li>Deniz Ünal</li>
<li>Ege Ekşi</li>
<li>Halis Bal</li>
<li>Harun Sami Çelik</li>
<li>Mehmet Said Yolcu</li>
<li>Zeynep Baydemir</li>

</ul>


# Table Of Contents

- [Table Of Contents](#table-of-contents)
  - [1. Executive Summary](#1-executive-summary)
    - [1.1 Introduction](#introduction)
  - [2. List and Status of Deliverables](#2-list-and-status-of-deliverables)
  - [3. Evaluation of Deliverables](#3-evaluation-of-deliverables)
  - [4. Evaluation of Tools and Processes](#4-evaluation-of-tools-and-processes)
  - [5. Table of Work Done by Each Team Member](#5-table-of-work-done-by-each-team-member)
  - [6. Deliverables](#6-deliverables)





<br/>

# 1. Executive Summary
## 1.1 Introduction/Project Description

Our project is a multi-faceted social media platform geared towards the main players of the gaming industry, those being developers, gamers and event organizers. The projects main goal is to become a  social media for video game enthusiasts to use for interacting with the community and discovering further communities they'd be interested in. Our secondary goal is to differantiate ourselves from existing social media that fills these niches, such as Reddit, by having unique core functionalities. The main functionalities users will interact with are the "Games", "Groups" and "Events" functionalities.

The main functionality concerning games and their communities is the "Games" page. This page will have an individual, unique page for every game by only giving the permission to create a game page to admins and verified developers. Initially, the database of games can be created by scraping various online game stores. The main games page will give the user ability to search, sort and filter games in order to find the main hub of a community. Each game page will host a review page to give an honest first impression to the users. The reviews functionality is especially important to ensure the game pages are community driven, and don't turn into a marketing tool. Indvidual pages will also have a forum that will act as the main interaction point for the players of those games.

The group functionality is going to be used to host any community that is related to gaming, but is not defined only by the a game. This can range from a group of friends that regularly play with eachother, to a community of users that favor a specific playstyle. To cover this range, they are two types of groups that are differantiated by their membership policy. A public group accepts anyone who wishes to join the community, while a private group accepts users by and appliation process. By having this distinction, we hope to cater to a diverse selection of users.

The forum functionality of the project is a multi purpose component that handles all the inter-community communication in the project. The usage of the forum structure was chosen because it is the main structure used in our main inspirations for the social aspects of the project, and works for both large and small communities. A forum will exist for each game, but also each group so that the project will be able to host small and medium sized communities.

The events functionality is an another core functionality of our project. The events page will be used to advertise various events, by professional event organizers or other community members. Those events range from large gaming conventions to online machinima performances. Gamers can filter those events to their interests and find opportunities to socialise with other gamers, participate in fun events or find new interests. 

There will be a lot of other functionalities to make the users experience more streamlined and interactive. Some of the highlights are: a customizable profile page that users can use to track their and others activites or highglight their achievements, a central feed users can use to browse all the forums they are subscribed to, a promotion system to act as a revenue generator, and a annotation feature to enchance the image posts.

In summary, we hope to create a central hub for the masive hobby that is video gaming. We tailored our core functionalities in a way that will result in a community driven social media that will also cater to proffesional users, so that the user does not feel alienated. We also think we achieved to differantiate ourselves from other social media so gamers will have a reason to choose us over competitors.

<h3>1.2 Project Status</h3>
<p>Our software engineering team consists of 12 members. Our primary objective this semester has been to equally distribute the work among the team members and improve the project with contributions from each of us. In order to that, at first we all discussed about tasks and try to reach a common decision. Afterwards we divided each task into sub-tasks and tried to give responsibility to
every member of team. Some tasks were challenging, so that they were assigned
more than one person.</p>

Initially, we agreed on a communication plan and weekly meeting time. We though that it will be beneficial to do our meetings face to face. Hence we hold our regular meetings on every Thursday in B5. Also, for the online communication we are using Whatsapp and Discord.

Then, everyone in the group created their own personal page and made a [research about a repository](https://github.com/bounswe/bounswe2023group5/wiki/Repository-Research). After that, we created our homepage and sidebar where all the links and information about the project can be found.

After these stuffs, we determined the core features of our project and the determined the [functional and non-functional requirements](https://github.com/bounswe/bounswe2023group5/wiki/Requirements) according to our studies. We did research on how the requirements are created and observed the functionalities of websites that is similar to our project idea.

To help the customer comprehend our project and demonstrate how it would seem in various situations, we have prepared mockups. After that, we developed user scenarios based our mockup designs. To show which components our application consists of and how our application will work, we first have designed Use Case and Class Diagrams based on our requirements. Then to validate those diagrams we designed Sequence Diagrams.

<h3>1.3 Future Plans</h3>
<p>We have worked on design issues until now. From now on, we will focus more on issues related to implementation. We are going to discuss about the tools and frameworks,
which might be useful for us for the next semester. We will decide language preferences for the project
and make some research about the project features. For example, we want to add a feature that enables users to signing up to our application with using their Steam accounts. For this feature we will make some research about the feasibility of it and read the Steam Web Api documentation. Also we will learn how to use Figma because it will help us to concretize the designs in our minds.</p>


# 2. List and Status of Deliverables

| Deliverable Name | Delivery Status | Due Date | Delivery Date |
| --- | --- | --- | --- |
| Up to Date Project Repository | Delivered | 10/04/2023, Monday | 10/04/2023, Monday |
| Requirements | Delivered | 10/04/2023, Monday | 23/03/2023, Thursday|
| Mockups and Scenarios | Delivered | 10/04/2023, Monday | 10/04/2023, Monday |
| Use Case, Class and Sequence Diagrams | Delivered | 10/04/2023, Monday | 10/04/2023, Monday |
| Project Plan & RAM | Delivered | 10/04/2023, Monday | 10/04/2023, Monday |
| Communication Plan | Delivered | 10/04/2023, Monday | 06/03/2023, Monday |
| Milestone Report | Delivered | 10/04/2023, Monday | 10/04/2023, Monday |

# 3. Evaluation of Deliverables

### 3.1 Project Repository

In order to manage the project as effectively as possible we have put our utmost effort to keep the wiki page organized and up to date. We have documented all our tasks as properly written issues with informative labels so that it will be easier to keep track of what to do and when to do. We have created clean README and wiki home page so that any visitor can find the information he/she wants without having to deal with clustered wiki pages. We have also created a nicely organized side bar to ease the process of navigating in the wiki. In order to make sure that pages created by different group members will follow the same style we have also created templates for wiki pages and issues. 

### 3.2 Requirements

We have seperated the requirements into two parts: Functional, and Non-Functional. We have divided Functional into User Requirements and System Requirements and divided both of them further to match categories with functionalities of our platform such as forum, game reviewing etc. This is done to ensure that related requirements stick together and in the design process whenever a group member or a visitor wants to clarify some details about the project, instead of going over the whole requirements page, he/she will only read the part that he/she is confused about.

### 3.3 Scenarios And Mockups
We have five main scenarios in our application: Unregistered User Scenario: Sign Up , Unregistered User Scenario: Search for a Game and Browse the Game Forum , Registered User Scenario: Create An E Sport Event , Registered User Scenario: Search and Join A Group , and Registered User Scenario: Enter a Forum And Make a Post. Each scenario demonstrates different features and functionalities of our application. We assigned 1 person per scenario. Each person described the steps required to complete the actions in their scenario. We used Figma, a design tool, to create mock-ups that visually represent the scenarios.  These scenarios align with our requirements and will be useful in the initialization process.


### 3.4 Software Design Documents in UML

Our team collaborated to create class, use-case , and sequence diagrams to illustrate and summarize our program's functionality. We completed the diagrams in accordance with our project requirements as per the guidance provided by the course instructors. We began by studying UML and constructing the class and use-case diagrams, then moved on to the sequence diagram. We decided to first design the class diagram , then the use-case diagram since both diagrams are necessary for designing the sequence diagram. The diagrams were created through a collaborative effort involving multiple team members and numerous productive discussions, utilizing the features of the Diagrams.net application. We will keep the diagrams up-to-date as the project progresses. Working on our design has allowed us to revisit and reconsider some of the items on our list of requirements. By adjusting the items we addressed, we were able to create an updated version of our requirement list that more precisely reflects our project than earlier versions. These design diagrams will be useful during the coding phase of our project as they depict most of the interactions between external users and the software components.

### 3.4.1 Use-Case Diagram

The Use-Case Diagram provides an overview of the system's functionality from a user's perspective. It presents a graphical representation of the way users and the system interact with each other and visually portrays the different routes that each user type can take to accomplish a specific task based on the project's specifications. Our use-case diagram encompasses the different pathways that may be taken by the seven identified user types, which include registered and non-registered users, administrators , game developers , event organizers , forum moderators and group moderators. Our use-case diagram demonstrates the organization and relationships between the system functionalities by using two specific arrows designed for this purpose. The <include> arrow indicates that one use case includes the functionality of another use case. This means that the included use case cannot be executed independently and must be executed as part of the including use case.  The <extends> arrow represents an "extend" relationship, which means that one use case extends the functionality of another use case. This is used when an optional behavior can be added to a use case. Overall, the Use-Case Diagrams were successful in communicating the system's functionality to all stakeholders, and they provided a solid foundation for the development of the system.


### 3.4.2 Class Diagram

The Class Diagram is a key design artifact that defines the structure of the system. It presents an overview of our project's organization by documenting all of the classes, properties, and operations of our software, as well as the relationships and dependencies between them. It provides a more detailed outline of the program's capabilities than the use-case and sequence diagrams. We have used five relationship arrows to describe relationships and dependencies between the classes : Association , Aggregation , Multiplicity , Composition and Directed Association. The Association arrow represents a relationship between two classes. Aggregation arrows are utilized to express a relationship between two classes that is not as strong as a direct association, indicating that the child class can exist independently of the parent element. The multiplicity arrows indicate the potential number of items that can be held by a class in our class diagram. Composition associations represent connections between classes where the contained object is dependent on the container class and only exists as long as the container class exists. A directed association indicates a robust connection between classes, emphasizing the direction of the relationship. Overall, the Class Diagrams were successful in providing a detailed view of the system's structure and helped to ensure that the team had a shared understanding of the system's architecture.
	
### 3.4.3 Sequence Diagram

The Sequence Diagram is a valuable tool for modeling the interactions between different components of the system. Sequence diagrams are utilized to illustrate the interactions among objects for a specific use case and to emphasize the classes and their connections through functions.

### 3.5 Project Plan & RAM

In order to keep track of contributions of each member a excel sheet for Responsibility Assignment Matrix is created which documents the contributors, reviewers, leads etc. By expanding on that we have also created a project plan excel sheet which also includes information about when group members started on working on these tasks and when did they finished them. Which helps us to determine which task take how much time and will also help in future when deciding on deadlines because we have more information on completion duration of tasks.

### 3.6 Communication Plan

The day the groups are announced we created a whatsapp group for temporary communication until we decided on a better option. After that we have decided that discord is the best platform for our communication and online meetings. But most of our meetings are done at CmpE building as most group members favored face to face meetings rather than online ones. In our first face to face meeting we have assigned some group members to find a suitable task management tool. Trello was chosen as that tool which we have used to distribute tasks. Apart from these github issues are also actively used to communicate on the course of some tasks. Usage of these tools provided us with fast communication which resulted in better team work. 

# 4. Evaluation of Tools and Processes

# 5. Table of Work Done by Each Team Member

# 6. Deliverables

## 6.1 Requirements
### 6.1.1 Software Requirement Specification
* [Requirements](https://github.com/bounswe/bounswe2023group5/wiki/Requirements)
### 6.1.2 Mockups
* [Authentication Mock Up](https://github.com/bounswe/bounswe2023group5/wiki/Authentication-Mock-Up)
* [Events Page Mock Up](https://github.com/bounswe/bounswe2023group5/wiki/Events-Page-Mock-Up)
* [Forum Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Forum-Mockup)
* [Game Reviews Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Game-Reviews-Mockup)
* [Games Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Games-Page)
* [Group Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Group-Pages)
* [Home Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Home-Page)
* [Profile Page Mockup](https://github.com/bounswe/bounswe2023group5/wiki/Profile-Page-Mockup)

### 6.1.3 Scenarios

* [Unregistered User Scenario: Sign Up](https://github.com/bounswe/bounswe2023group5/wiki/Unregistered-User-Scenario:-Sign-Up)
* [Unregistered User Scenario: Search for a Game and Browse the Game Forum](https://github.com/bounswe/bounswe2023group5/wiki/Unregistered-User-Scenario:-Search-for-a-Game-and-Browse-the-Game-Forum)
* [Registered User Scenario: Create An E Sport Event](https://github.com/bounswe/bounswe2023group5/wiki/User-Scenario-For-Create-An-E-Sport-Event)
* [Registered User Scenario: Create Post in a Game Forum](https://github.com/bounswe/bounswe2023group5/wiki/Registered-User-Scenario:-Create-Post-in-a-Game-Forum)
* [Registered User Scenario: Search For Groups and Join A Group](https://github.com/bounswe/bounswe2023group5/wiki/Registered-User-Scenerio:-Search-For-Groups-and-Join-A-Group)



## 6.2 Software design documents in UML




## 6.3 Project plan, RAM


