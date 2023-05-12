## Important Issues Related to the Practice Application
<details><summary>Week 8 </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023) | Discussion | - | 1.5 hours|
| Learning Docker and Swagger | Research| [#145](https://github.com/bounswe/bounswe2023group5/issues/145) | 4 hours|
</ul>
</details>

<details><summary>Week 9 </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Searching For an External API| Research | [#146](https://github.com/bounswe/bounswe2023group5/issues/146) | 4 hours|

</ul>
</details>

<details><summary>Week 10 </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending and Moderating Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | - | 2 hours|

</ul>
</details>

<details><summary>Week 11 </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Creating the Schema for Practice App | Feature |  | 1.5 hours|

</ul>
</details>

<details><summary>Week 12 (11.05.23 - 17.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting #10| Discussion | - | 1 hour 30 mins|
| Implementing a Get Endpoint for Practice App | Feature | [#211](https://github.com/bounswe/bounswe2023group5/issues/211) | 3.5 hours|
| Implementing a Post Endpoint for Practice App | Feature | [#210](https://github.com/bounswe/bounswe2023group5/issues/210) | 4 hours|
| Writing Unit Tests for Endpoints | Test | [#275](https://github.com/bounswe/bounswe2023group5/issues/275) | 2 hours |
| Creating a Documentation Page | Documentation | [#309](https://github.com/bounswe/bounswe2023group5/issues/309) | 2 hours |
| Creating Frontend Page for Practice App | Feature | [#277](https://github.com/bounswe/bounswe2023group5/issues/277) | 3 hours |
| Creating Individual Contribution Section for Milestone Report | Documentation | [#338](https://github.com/bounswe/bounswe2023group5/issues/338) | 4 hours |
</ul>
</details>
</blockquote>

## Third-Party URI

I have used EsportApi as an external api. In this api the leagues, players, teams and tournaments for esport can be reached. To use endpoints of api at least two headers which are X-RapidAPI-Key and X-RapidAPI-Host should be given in request. You can check the webpage of api from [here](https://rapidapi.com/fluis.lacasse/api/esportapi1).

   <blockquote> 
<h3> GET: Tournaments </h3>
     Searches for tournament categories in esport.<br>
     <b>route:</b> <i>https://esportapi1.p.rapidapi.com/api/esport/tournament/categories
</blockquote>


## API Functions

 <blockquote> 
<h3> POST: Insert Tournaments </h3>
      Allows users to find esport tournaments from Esport Api. Users should give the email in the request body, and the endpoint will issue a request to the Tournaments endpoint of the external api. The tournaments are then stored in the database together with the user's email address provided.<br>
     <b>route:</b> <i>api/v1/games/tournaments
</blockquote>

<blockquote>
<h3> GET: Get Tournaments By Email </h3>
     Allows users to access the tournaments they have previously searched. To access those tournaments user should provide email that they used before to find tournaments in the request body.<br>
     <b>route:</b> <i>api/v1/games/tournaments
</blockquote>

The detailed documentation can be reached from [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Esport-Tournaments).

## Unit Tests
For the unit tests JEST framework is used. Each possible scenario is covered to ensure that the code is implemented in a right way to work properly.

### GET /tournaments

#### Test Cases:

These tests ensures that the API endpoint GET /api/v1/games/tournaments works correctly when valid email is provided in the request parameters. It should return a HTTP status code of 200 and tournaments list.

 - Case 1: When a registered user's email is provided, it should return status code 200 and tournaments with that user's email address. 

![image](https://github.com/bounswe/bounswe2023group5/assets/112198215/7f66d906-0d63-4f8c-8f92-c7d6d09685cd)

  - Case 2: When a non-registered user's email is provided, it should return status code 404 and a not found error message.

![image](https://github.com/bounswe/bounswe2023group5/assets/112198215/ce7f97ba-15d2-4a22-9ab3-6a8455d3d790)


### POST /tournaments 

These tests ensures that the API endpoint POST /api/v1/games/tournaments works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

#### Test Cases:
- Case 1: When a user email is provided in request body, it should return status code 201 and insert tournaments in database with user email.

![image](https://github.com/bounswe/bounswe2023group5/assets/112198215/d8d2d3f8-e210-40f9-a6f5-228b260a6a8d)

- Case 2: When a user email is not provided in request body, it should return status code 404 and a not found error message.

![image](https://github.com/bounswe/bounswe2023group5/assets/112198215/add52a77-5944-40a3-ae06-3adbd8a82be2)


## Sample Calls

### POST /tournaments

![image](https://github.com/bounswe/bounswe2023group5/assets/112198215/47af7bbe-1244-4d72-b4c6-88217229b7fd)


### GET /tournaments

![image](https://github.com/bounswe/bounswe2023group5/assets/112198215/dc7bb4a6-c695-4b2e-a9b7-c33afef1ff78)


## Challenges
In this project, I had to overcome some challenges. First of all, I didn't have any knowledge about frontend at first. I had many problems with pushing my changes using git. Also, I had some challenges because the main branch was changing very often. I tried to keep my code updated but i had some problems because of the changes. 




