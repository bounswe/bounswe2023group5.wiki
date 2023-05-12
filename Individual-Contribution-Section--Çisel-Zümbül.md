## Contributions 
<blockquote>
<details><summary>Week 7 (13.04.23 - 19.04.23 <b>Mostly Spring Break</b>) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023) | Discussion | - | 1 hour 30 mins|
| Learning How To Use Git Effectively | Research| [#124](https://github.com/bounswe/bounswe2023group5/issues/124) | 4 hours|
</ul>
</details>

<details><summary>Week 8 (20.04.23 - 26.04.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Research about NodeJS and Learning The Basics| Research | [#123](https://github.com/bounswe/bounswe2023group5/issues/123) | 5 hours|
| Research about Docker and Looking For Some Fundamental Commands| Research | [#125](https://github.com/bounswe/bounswe2023group5/issues/125) | 1 hours 30 mins|
| Searching For API Candidates to Use In Our Practice App| Research | [#126](https://github.com/bounswe/bounswe2023group5/issues/126) | 4 hours|

</ul>
</details>

<details><summary>Week 9 (27.04.23 - 03.05.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending and Note Taking Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | - | 2 hours|

</ul>
</details>

<details><summary>Week 10 (04.05.23 - 10.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Adding The Notes Of Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | [#156](https://github.com/bounswe/bounswe2023group5/issues/156) | 1 hour|
| Moderating Weekly Team Meeting #9 | Discussion | [#168](https://github.com/bounswe/bounswe2023group5/issues/168) | 1 hour 45 mins|
| Implementing a Post Endpoint for Practice App | Feature | [#193](https://github.com/bounswe/bounswe2023group5/issues/193) | 5 hours|
| Creating the Schema of MongoDb GameReview Collection for Practice App | Feature | [#191](https://github.com/bounswe/bounswe2023group5/issues/191) | 2 hours|

</ul>
</details>

<details><summary>Week 11 (11.05.23 - 17.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting #10| Discussion | - | 1 hour 30 mins|
| Implementing a Get Endpoint for Practice App | Feature | [#237](https://github.com/bounswe/bounswe2023group5/issues/237) | 4 hours|
| Creating Game Reviews Frontend Page for Practice App | Feature | [#242](https://github.com/bounswe/bounswe2023group5/issues/242) | 1 hour|
| Writing Unit Tests For Game Review Endpoints | Test | [#252](https://github.com/bounswe/bounswe2023group5/issues/252) | 2 hours |
| Research about Swagger | Research | [#125](https://github.com/bounswe/bounswe2023group5/issues/125) | 1 hour 30 mins|
| Creating a Documentation Page for Game Reviews API | Documentation | [#288](https://github.com/bounswe/bounswe2023group5/issues/288) | 2 hours |
| Preparing "Overall Status" Part of the Milestone Report | Documentation | [#321](https://github.com/bounswe/bounswe2023group5/issues/321) | 2 hours |
| Creating Individual Contribution Section for Milestone Report | Documentation | [#322](https://github.com/bounswe/bounswe2023group5/issues/322) | 4 hours |
</ul>
</details>
</blockquote>

## Third Party APIs
OpenCritic is a website that compiles reviews of video games from various online publications and calculates an average score based on these review scores. For the practice app, I'm utilizing two different endpoints from the [OpenCritic API](https://rapidapi.com/opencritic-opencritic-default/api/opencritic-api). The purpose of my page is to display a few reviews to users about the game they have searched for.

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> GET: Game Search </h3>
     Searches OpenCritic for games with similar names or titles.<br>
     <b>route:</b> <i>https://opencritic-api.p.rapidapi.com/games/search
</blockquote>

 <blockquote> 
<h3> GET: Reviews For Game </h3>
     Gets reviews for a game with a specific Game ID. <br>
     <b>route:</b> <i>https://opencritic-api.p.rapidapi.com/reviews/game/{gameid}
</blockquote>

For a detailed documentation, you can check [here](https://app.swaggerhub.com/apis-docs/OpenCritic/OpenCritic-API/1.0.0#/Search/searchGames).

## Created API Functions
 <blockquote> 
<h3> POST: Insert Game Reviews </h3>
      Allows users to search for the top three reviews for a game of their choice from OpenCritic's database of game reviews. Users can input the name of the game in the request body, and the endpoint will issue a request to the Game Search endpoint of the OpenCritic API to obtain the unique ID of the game. Subsequently, the endpoint queries the Game Reviews endpoint using the obtained ID to retrieve the top three reviews for the game. The reviews are then stored in the database together with the user's email address provided in the request body.<br>
     <b>route:</b> <i>api/v1/games/review
</blockquote>

<blockquote>
<h3> GET: Get Game Reviews By Email </h3>
     Allows users to access a chronologically ordered list of the reviews they have previously searched. Accomplishes that by querying the database with the user's email address, which is provided in the request as a query parameter<br>
     <b>route:</b> <i>api/v1/games/review
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Game-Reviews).

## Unit Tests


## Sample Calls

## Challenges