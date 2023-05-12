## Member
Name: [Harun Sami Çelik](https://github.com/bounswe/bounswe2023group5/wiki/Harun-Sami-%C3%87elik)
<br>
Group: 5


## Contributions 
<blockquote>
<details><summary>Week 7 (13.04.23 - 19.04.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023) | Discussion | - | 1 hour 30 mins|
</ul>
</details>

<details><summary>Week 8 (20.04.23 - 26.04.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |


</ul>
</details>

<details><summary>Week 9 (27.04.23 - 03.05.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | - | 2 hours|
| Learning Docker and Swagger| Research | [#154](https://github.com/bounswe/bounswe2023group5/issues/154) | 4 hours|
| Search For A Sample API| Research | [#155](https://github.com/bounswe/bounswe2023group5/issues/155) | 3 hours|

</ul>
</details>

<details><summary>Week 10 (04.05.23 - 10.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#9](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%239-Notes-04.05.2023) | Discussion | - | 2 hours|
| Implementing a Get Endpoint for Practice App | Feature | [#279](https://github.com/bounswe/bounswe2023group5/issues/279) | 5 hours |
| Implementing a Post Endpoint for Practice App | Feature | [#281](https://github.com/bounswe/bounswe2023group5/issues/281) | 5 hours |

</ul>
</details>

<details><summary>Week 11 (11.05.23 - 17.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#10](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%2310-Notes-11.05.2023)| Discussion | - | 1 hour 30 mins|
| Creating Rock Paper Scissors Frontend Page | Feature | [#340](https://github.com/bounswe/bounswe2023group5/issues/340) | 2 hours |
| Implementing Tests for Choice Endpoints | Test | [#342](https://github.com/bounswe/bounswe2023group5/issues/342) | 2 hours |
| Creating Individual Contribution Section for Milestone Report | Documentation | [#344](https://github.com/bounswe/bounswe2023group5/issues/344) | 2 hours|
| Creating a Documentation Page for Rock Paper Scissors API | Documentation | [#341](https://github.com/bounswe/bounswe2023group5/issues/341) | 2 hours|

</ul>
</details>
</blockquote>

## Third Party APIs
[FreeToGame](https://www.freetogame.com/) is a platform that creates an ecosystem that brings all the best Free-to-Play Games and MMO Games into one place while rewarding gamers with free premium in-game loot, special offers and exclusive perks. They also have an api to list all the Free-to-Play Games and MMO Games. For the practice app, I'm utilizing one endpoint from the [FreeToGame API](https://www.freetogame.com/api-doc). The purpose of my page is to display informations about the games based on the given category.

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> GET: Choice </h3>
     Returns a Rock Paper Scissors game played with an ai via our choice.<br>
     <b>route:</b> <i>https://www.freetogame.com/api/games?choice=choice_name
</blockquote>

For the api doc, you can check [here](https://rapidapi.com/mer747/api/rock-paper-scissors13/).

## Created API Functions
 <blockquote> 
<h3> POST: Insert Games Based on Choice </h3>
      Allows users to search for the games based on their Rock Paper Scissors choice from FreeToGame's database. Users can input the choice in the request body, and the endpoint will issue a request to url(https://www.freetogame.com/api/games?choice=choice_name) of the FreeToGame API to obtain the informations about games. These informations are then stored in the database together with the user's email address and choice provided in the request body.<br>
     <b>route:</b> <i>api/v1/games/choice
</blockquote>

<blockquote>
<h3> GET: Get RockPaperScissors Responses via Email </h3>
     Allows users to access a chronologically ordered list of the games they have previously played. Accomplishes that by querying the database with the user's email address, which is provided in the request as a query parameter<br>
     <b>route:</b> <i>api/v1/games/choice
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Rock-Paper-Scissors).

## Unit Tests
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /choice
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
        "Game info is inserted to database successfully"
      );
    });
```
  - Case 2: When email field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.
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
  - Case 3: When choice field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
    test("should respond with status code 400 and a error message in json with missing choice", async function () {
      const response = await request(app).post(url).send(missingChoiceData);
      expect(response.status).toEqual(400);
      expect(response.headers["content-type"]).toMatch(/json/);
      expect(response.body.status).toEqual("Error");
      expect(response.body.message).toEqual(
        "You should provide all the necessary fields"
      );
    });
```
 - Case 4: When wrong choice is provided, it should return status code 400 and an error message stating that no choice found, please check the correct parameters.
```javascript
    test("should respond with status code 400 and a error message in json with wrong choice", async function () {
      const response = await request(app).post(url).send(wrongChoice);
  
      expect(response.status).toEqual(400);
      expect(response.headers["content-type"]).toMatch(/json/);
      expect(response.body.status).toEqual("Error");
      expect(response.body.message).toEqual(
        "No choice found, please check the correct parameters."
      );
    });
  
```

### GET /review
These test are responsible for ensuring that the API endpoint GET /api/v1/games/choice works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and game reviews from the database if a registered user's email address is provided. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
- Case 1: When a registered user's email is provided, it should return status code 200 and previous responses that is made to /choice endpoint that is associated with that user's email address. 
```javascript
    test("should respond with status code 200 and a success message in json with correct data  ", async function () {
      const response = await request(app).get(registeredUserUrl);
      expect(response.status).toEqual(200);
      expect(response.headers["content-type"]).toMatch(/json/);
      expect(response.body[0].user_email).toBeDefined();
      expect(response.body[0].user_choice).toBeDefined();
      expect(response.body[0].user_beats).toBeDefined();
      expect(response.body[0].ai_choice).toBeDefined();
      expect(response.body[0].ai_beats).toBeDefined();
      expect(response.body[0].result).toBeDefined();
    });

```
 - Case 2: When a non-registered user's email is provided, it should return an empty array.
```javascript
    test("should return an empty array with a non registered user email ", async function () {
      const response = await request(app).get(nonRegisteredUserUrl);
      expect(response.status).toEqual(200);
      expect(response.headers["content-type"]).toMatch(/json/);
      expect(response.body.length).toEqual(0);
    });
```
## Sample Calls
### Third Party Api Sample Call(GET https://rock-paper-scissors13.p.rapidapi.com/?choice=paper)

#### Response
```json
{
    "user": {
        "name": "paper",
        "beats": "rock"
    },
    "ai": {
        "name": "rock",
        "beats": "scissors"
    },
    "result": "You win"
}
```

### Practice App Api Sample Post Call(POST /api/v1/games/choice)

#### Request
```json
{
    "choice":"paper",
    "userEmail":"harunsami@gamil.com"
}
```

#### Response
```json
{
    "status": "success",
    "message": "Game info is inserted to database successfully"
}
```


### Practice App Api Sample Get Call(GET /api/v1/games/choice?userEmail=test@email.com)

#### Response
```json
[
    {
    "user_email": "test@email.com",
        {
    "user": {
        "name": "paper",
        "beats": "rock"
    },
    "ai": {
        "name": "rock",
        "beats": "scissors"
    },
    "result": "You win",
    "createdAt": "2023-05-12T10:34:05.643Z"
    }
]
```



## Challenges

I needed to learn many things that I didn't have much experience with, despite having a moderate amount of knowledge beforehand. Such as git commands, Docker, Swagger, mongodb and nodeJS. 