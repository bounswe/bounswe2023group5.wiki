# Practice App Report (Group 5)
# 1. Table of Work Done by Each Team Member
* [Bilal Atım](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Bilal-At%C4%B1m)
* [Halis Bal](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contributions-for-Practice-App-Halis-Bal)
* [Ali Başaran](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Ali-Başaran)
* [Zeynep Baydemir](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Zeynep-Baydemir)
* [Alperen Bırçak](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribitions-for-Alperen-B%C4%B1r%C3%A7ak)
* [Harun Sami Çelik](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Harun-Sami-%C3%87elik)
* [Ege Ekşi](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Ege-Ek%C5%9Fi)
* [Arda Kabadayı](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Arda-Kabaday%C4%B1)
* [Can Uzduran](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Can-Uzduran)
* [Deniz Ünal](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Deniz-%C3%9Cnal)
* [Mehmet Said Yolcu](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section-Mehmet-Said-Yolcu)
* [Çisel Zümbül](https://github.com/bounswe/bounswe2023group5/wiki/Individual-Contribution-Section--%C3%87isel-Z%C3%BCmb%C3%BCl)


# 2. Executive Summary
## Summary Of Project

Our practice app is a game application that uses a combination of 12 POST and 12 GET methods to gather information from users and make requests to an external API. The response that is received from the external API is then stored in a database and can be accessed using the GET methods. The application requires users to enter their email addresses to access the APIs and corresponding collections from the database.

The POST methods are used to make requests to an external API and insert the response to database. Each method corresponds to a different functionality. For example, users may want to search for games based on the category. In this case user email, category and the response that is returned from [FreeToGame Api](https://www.freetogame.com/api-doc) will be inserted to database. Or user may want to get some game suggestions from ChatGpt based on the given enjoyed games and preferred game type inputs. In this case user email, category and the response that is returned from [ChatGpt Api](https://platform.openai.com/docs/guides/chat) will be inserted to database.

The GET methods are used to retrieve data from the database based on the user's email address. Each functionality(endpoint) has its own collection within the database. For instance, if the user wants to see previous game suggestions, they can send a GET request to our /suggestion endpoint to display the history of responses they got.

The frontend of the application serves as the interface allow users to enter their email addresses and make requests to our APIs. Our frontend is basic and user-friendly. You can easily navigate between functionalities by using the navigation that is located above the pages. Users can also enter data for the different functionalities using input fields. Once the data is submitted, the POST request is sent to process the data and store it in the database. After pressing the refresh the GET request is sent to retrieve the response that is returned from external API.

Our database is the storage unit of our application, serving as the repository for all the responses that is collected from external APIs. As a database we decided to use MongoDb because it is faster and flexible. Each collection within the database contains user_email field, allowing the application to retrieve data based on the user's unique identifier.

In conclusion, our practice app is a web-based platform that offers a different functionalities about games to the users. The combination of POST and GET methods, external APIs, intuitive frontend, and optimized database makes the application fast, efficient, and reliable.

## Overall Status
As a team, we began by holding a meeting where everyone read and discussed the project description, laying the foundation for a coherent approach to the project. In the same meeting, we made the decision to learn how to use Git effectively, which is essential for version control when working on software development projects. We also held a poll to decide on the framework we would use and chose **Node** for backend, **React** for frontend and **Jest/Supertest** for testing, taking into account the advantages of these tools for our project. Every team member took the initiative to become familiar with these technologies, ensuring that they could make significant contributions to the project.
Every team member was also responsible for searching for third APIs that we can utilize in our application. After researching external APIs, we've designed a cohesive app and assigned each team member an endpoint. However, we later realized that we needed to utilize at least one external API per team member and adjusted their design accordingly. We successfully adapted to this changes and assigned a task to each member to find an external API of their choice. Each team member selected a functionality about games, which is the main theme of our next term project. In order to provide this functionality each team member implemented their POST and GET endpoints, wrote frontend code for their feature, and tested it thoroughly using unit tests. After locally deploying the project using Docker, everybody is also performed manuel tests ensuring the availability and functionality of our application. The final result was an application with various functionalities relating to games on each page, which met all the requirements outlined in the project description. Overall, the team's structured approach, collaboration, and technical capability made the project a success. 

## Description of the Basic Functionality of the Project
### Login
Since we decided to seperate each user's requests, queries and collections seperately, we need to identify them. Hence we are decided to implement this feature via
using email addresses of the users. So at the very start of the project, visitor comes accross with a login page and via entering his/her email address (s)he enables
us to identify the user, hence in a simple terms we can personalize our application to each user via this feature.

![login](https://github.com/bounswe/bounswe2023group5/assets/99494301/7cc9b20a-6ee4-4b5f-a651-5af72fe36247)


* For further steps we will be using **reportadmin@mail.com** as our user identifier

### API Selection
Each team member implemented his/her own personal API that is using a third party external API. In order to enable user to select which API (s)he going to use, we
implemented a dropdown mechanism. Via this feature, user can select which API (s)he going to use.

<p align="center">
  <img src="https://github.com/bounswe/bounswe2023group5/assets/99494301/232b122f-74e7-4f4c-b367-d340c28dac67" />
</p>

* For further steps we will be using **Hearthstone Cards** as our API (Details in [here](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App---Card-By-Name))

### Sample Requests and Responses
One can use this selected API by giving a Hearthstone Card name as a string input and add this card to their collection (personal) by clicking **Submit Button** 
(will use POST endpoint of the implemented API -- besides GET endpoint of the external API). For illustration purposes we will be adding the card named "Screaming
Banshee" to the collection of our user (remember the user that has logged in already).

![after1](https://github.com/bounswe/bounswe2023group5/assets/99494301/6d34c2ed-c145-4ac8-81ee-812daf0bfc6b)

After clicking "Submit" button user, can his/her collection of cards. Below example is occured after adding one card

![after2](https://github.com/bounswe/bounswe2023group5/assets/99494301/4020dda1-170c-40ba-8da6-79925a081fab)


Users may add as many cards to their collection as they want (as MongoDb Schema holds). Below example is occured after adding 3 cards that are named "Screaming
Banshee", "Bone Breaker" and "Deathchiller". One can also observed that, occurences of cards are shown in a sorted order where timestamp (creation time) is taken
as the sorting criterion.

![after3](https://github.com/bounswe/bounswe2023group5/assets/99494301/d022fc49-f2f8-4762-846f-e31fef7be962)



## URL of practice app code and the tag
* Tag Url: https://github.com/bounswe/bounswe2023group5/releases/tag/Group5-Practice-App-Release-v.0.1
* Deployed App (Frontend) Url: http://ec2-16-16-198-120.eu-north-1.compute.amazonaws.com
* Deployed Backend Url: http://ec2-13-50-234-219.eu-north-1.compute.amazonaws.com:3001

## Documented API
* One can view the all functionalities of the external APIs that have been used as well as documentation of each implemented endpoints of team members from [here](https://github.com/bounswe/bounswe2023group5/wiki/General-API-Documentation)
* One can also view documentation of each API individually by visiting sidebar of our [wiki page](https://github.com/bounswe/bounswe2023group5/wiki) (under *API Documentation* section)

## Any information we may need to test your application

* Clone the application locally.
* Go to api folder
* Run npm install
* Run npm run test(You need to have an .env file).

## Docker Build Instructions

* Clone the repository to your local.

* Change to current working directory to bounswe2023group5/practice-app/

* Set up following environment variables (you can use a .env file for this)

    * REACT_APP_API_URL

    * REACT_APP_BASE_URL

    * PORT

    * BASE_URL

    * DATABASE_URL

    * STEAM_API_KEY

    * RAWG_API_KEY

    * RETOOL_API_KEY

    * API_KEY

    * API_KEY_GAME_REVIEW
    
    * HEARTHSTONE_API_SINGLE_CARD_KEY

    * X-RapidAPI-Key

* Run "docker compose build", this builds the images of the project.

* Run "docker compose up --detach", this runs the images as configured in the compose.yml

* To stop the application, run "docker compose down".

## Challenges We Met As A Group:
* Deciding as a team which tool to use for building the Practice App
* Dividing the team into frontend and backend groups and allowing everyone to choose the group they prefer
* Assigning tasks to each member to ensure everyone has a task they can and want to work on
* Listing the things everyone needs to learn, such as Javascript, Docker, React
* Setting up meetings within each group for frontend and backend separately
* Effectively using Github with the group members
* Ensuring effective communication between group members
* Writing clear and comprehensive documentation about the tasks to be done
* Reading, understanding, and implementing the documentation written
* Taking note of information, tasks, and warnings shared on communication channels
* Ensuring important messages do not get lost amidst excessive communication
* Checking and reviewing the work of other group members
* Providing help to struggling team members
* Merging the work done by different team members
* Resolving conflicts that arise
* Approving merge requests
* Identifying and resolving errors
* Failing to complete tasks on time leading to delays in other tasks
* Branch clutter caused by failure to delete branches after merging
* Testing each task before merging it

## Meetings Related To Practice App
* [Meeting #7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023)
* [Meeting #8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023)
* [Meeting #9](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%239-Notes-04.05.2023)
* [Meeting #10](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%2310-Notes-11.05.2023)

