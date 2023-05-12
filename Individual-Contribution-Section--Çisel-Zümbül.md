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
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /review
These tests are responsible for ensuring that the API endpoint POST /api/v1/games/review works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

#### Test Cases:
  - Case 1: When correct data is provided, it should return status code 201 and a success message
```javascript
   test("should respond with status code 201 and a success message in json with correct data  ", async function () {
    const response = await request(app).post(url).send(correctPostData);
    expect(response.status).toEqual(201);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("success");
    expect(response.body.message).toEqual(
      "Game reviews for the game Human: Fall Flat are inserted to the database successfully"
    );
  });
```
  - Case 2: When email field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.
```javascript
   {
    test("should respond with status code 400 and a error message in json with missing email", async function () {
    const response = await request(app).post(url).send(missingEmailData);
    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
   }
```
  - Case 3: When game name field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
    test("should respond with status code 400 and a error message in json with missing email", async function () {
    const response = await request(app).post(url).send(missingEmailData);
    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```
 - Case 4: When sort option is provided, it should still return status code 201 and a success message.
```javascript
    test("should respond with status code 400 and a error message in json with missing game name", async function () {
    const response = await request(app).post(url).send(missingGameNameData);
    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
  
```

### GET /review
These test are responsible for ensuring that the API endpoint GET /api/v1/games/review works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and game reviews from the database if a registered user's email address is provided, otherwise it should return a not found error message. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
- Case 1: When a registered user's email is provided, it should return status code 200 and all game reviews associated with that user's email address. 
```javascript
 test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(2);
    expect(response.body[0].user_email).toBeDefined();
    expect(response.body[1].user_email).toBeDefined();
    expect(response.body[0].game_id).toBeDefined();
    ...
    ...
    ...
  });

```
 - Case 2: When a non-registered user's email is provided, it should return status code 404 and a not found error message.
```javascript
    test("should return a not found error with a non registered user email ", async function () {
    const response = await request(app).get(nonRegisteredUserUrl);
    expect(response.status).toEqual(404);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.message).toEqual("There is no game that you've searched for its reviews before");
  });
```
## Sample Calls

## Challenges
In this project, I've encountered some challenges. Firstly, I wasn't familiar enough the Node.js and the JEST testing framework. I also haven't used non relational database before. Funny thing, we've chosen all of these technologies to implement things easily, however considering the time spent to get to learn them, maybe they weren't the best choices after all. Secondly, we had hard time in understanding the description of the project, we couldn't come to a mutual understanding for a long time, ended up having a lot of long meetings to make sure we were on the same page and this kept us from even starting to the project. Due to this delays, we had to do everything almost at the last moment and it was very stressful. To address these challenges in future projects, it would be important to carefully evaluate the technology choices considering the team's expertise and project requirements. Additionally, we shouldn't hesitate to ask many questions to ensure everyone understands the project objectives and timeline, which can help avoid delays and prevent a last-minute rush to complete the project.