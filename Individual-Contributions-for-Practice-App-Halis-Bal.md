## Member
Name: [Halis Bal](https://github.com/bounswe/bounswe2023group5/wiki/Halis-Bal)
<br>
Group: 5


## Contributions 
<details><summary>Week 7</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023) | Discussion | - | 1 hour 30 mins|
</ul>
</details>
<details><summary>Week 8</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
| Practice App: Learning NodeJS | Research | [#127](https://github.com/bounswe/bounswe2023group5/issues/127) | 5 hours
| Practice App: Learning Docker and Swagger | Research | [#128](https://github.com/bounswe/bounswe2023group5/issues/128) | 3 hours
| Practice App: Search For A Sample API | Research | [#134](https://github.com/bounswe/bounswe2023group5/issues/134) | 2 hours
</ul>
</details>

<details><summary>Week 9</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | - | 2 hours
</ul>
</details>

<details><summary>Week 10</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#9](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%239-Notes-04.05.2023) | Discussion | - | 2 hours
| Implementing a Post Endpoint for Practice App | Feature | [#203](https://github.com/bounswe/bounswe2023group5/issues/203) | 5 hours
| Implementing a Get Endpoint for Practice App | Feature | [#213](https://github.com/bounswe/bounswe2023group5/issues/213) | 2 hours
| Creating the Schema of MongoDb GameSuggestions Collection for Practice App | Feature | [#214](https://github.com/bounswe/bounswe2023group5/issues/214) | 1 hours
</ul>
</details>

<details><summary>Week 11</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#10](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%2310-Notes-11.05.2023) | Discussion | - | 1 hours 30 mins
| Creating GameSuggestions Frontend Page | Feature | [#253](https://github.com/bounswe/bounswe2023group5/issues/253) | 2 hours
| Writing Unit Tests For Game Suggestion Endpoints | Test | [#254](https://github.com/bounswe/bounswe2023group5/issues/254) | 2 hours
| Updating GameSuggestions API | Feature | [#265](https://github.com/bounswe/bounswe2023group5/issues/265) | 2 hours
| Creating a Documentation Page for Game Suggestions API | Documentation | [#305](https://github.com/bounswe/bounswe2023group5/issues/305) | 2 hours
| Creating Individual Contribution Section for Milestone Report | Documentation | [#329](https://github.com/bounswe/bounswe2023group5/issues/329) | 1 hours

</ul>
</details>

## Third Party APIs
[Retool](https://retool.com/) is a platform that provides an environment to create workflows based on custom logics. It enables us to run their workflows using a webhook. I was able to use ChatGPT for free using Retool's workflows. So I created a workflow to send request to ChatGPT and get an endpoint from Retool to send prompts.

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> POST: Webhook </h3>
     Using a private key, it runs the designed workflow and returns the response.<br>
     <b>route:</b> <i>https://api.retool.com/v1/workflows/
</blockquote>

It is not a public API, you have to create an account and create your endpoint yourself. You can check [here](https://docs.retool.com/docs/retool-workflows-triggers#webhook) to see their workflow documentation.

## Created API Functions
 <blockquote> 
<h3> POST: Insert Game Suggestions Based on User Prompt </h3>
      Generates five different game suggestions based on user inputs. User should provide Enjoyed Games and Preferred Game Type informations. Based on these inputs, creates a prompt and sends the prompt to gpt-3.5-turbo model. Fetchs the suggestions from the API, then inserts the results into the MongoDB database with user inputs and user email. <br>
     <b>route:</b> <i>api/v1/games/suggestion
</blockquote>

<blockquote>
<h3> GET: Get Game Suggestion Responses for Given Email </h3>
     Provides users a chronologically ordered list of the game suggestions they have previously asked for. Gets that data by querying the database with the user's email address, which is provided in the request as a query parameter.<br>
     <b>route:</b> <i>api/v1/games/suggestion
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Game-Suggestions).

## Unit Tests
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /suggestion
These tests are responsible for ensuring that the API endpoint POST /api/v1/games/suggestion works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

#### Test Cases:
  - Case 1: When correct data is provided, it should return status code 201 and a success message
```javascript
  test("should respond with status code 201 and a success message in json with correct data  ", async function () {
    const response = await request(app).post(url).send(correctPostData);

    expect(response.status).toEqual(201);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("success");
    expect(response.body.message).toEqual(
      "Game suggestion is inserted to database successfully"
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
  - Case 3: When enjoyedGames field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
  test("should respond with status code 400 and a error message in json with missing enjoyed games", async function () {
    const response = await request(app).post(url).send(missingEnjoyedGamesData);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```
 - Case 4: When preferredGameType field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.
```javascript
  test("should respond with status code 400 and a error message in json with missing preferred game type", async function () {
    const response = await request(app).post(url).send(missingPreferredGameData);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
  
```

### GET /suggestion
These test are responsible for ensuring that the API endpoint GET /api/v1/games/suggestion works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and game reviews from the database if a registered user's email address is provided. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
- Case 1: When a registered user's email is provided, it should return status code 200 and previous responses that is made to /suggestion endpoint that is associated with that user's email address. 
```javascript
  test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(3);
    expect(response.body[0]._id).toBeDefined();
    expect(response.body[0].enjoyed_games).toBeDefined();
    expect(response.body[0].preferred_game_type).toBeDefined();
    expect(response.body[0].ai_suggestion).toBeDefined();
    expect(response.body[0].createdAt).toBeDefined();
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
### Third Party Api Sample Call(POST "https://api.retool.com/v1/workflows/e405ad45-1b1f-4365-bacb-fd0eedb25a5d/startTrigger?workflowApiKey={RETOOL_API_KEY}")
Since it is a private API, you should create your own workflow and enter your API key to send the request.

#### Request
```json
{
    "prompt":"As a game recommendation program, I would like you to suggest five games based on a user's input, which will include their preferred type of games and games they have enjoyed in the past. Please provide the best recommendations possible based on the information provided in English. User prefers Action type of games. We asked the user about some examples of games he/she enjoyed. Here is the response: League of Legends and CS GO."
}
```

#### Response
```json
{
    "data":"Based on your preference for action games and enjoyment of League of Legends and CS GO, here are five game recommendations:\n\n1. Super Mario Odyssey - a popular and fun platformer game on the Nintendo Switch.\n2. Ori and the Will of the Wisps - a visually stunning and challenging platformer game available on multiple platforms.\n3. Celeste - a critically acclaimed and highly awarded platformer game with a touching story and beautiful design.\n4. Hollow Knight - a challenging and atmospheric platformer game with a deep and immersive world to explore.\n5. Rayman Legends - a colorful and engaging platformer game with a great emphasis on co-op and multiplayer gameplay."
}
```

### Practice App Api Sample Post Call(POST /api/v1/games/suggestion)

#### Request
```json
{
    "userEmail":"test@test.com",
    "preferredGameType": "Action",
    "enjoyedGames": "Counter Strike 1.6 and Metin 2"
}
```

#### Response
```json
{
    "status": "success",
    "message": "Game suggestion is inserted to database successfully"
}
```


### Practice App Api Sample Get Call(GET /api/v1/games/suggestion?userEmail=test@test.com)

#### Response
```json
[
  {
    "_id": "645e3d9ed714970cbba7d2b9",
    "enjoyed_games": "Fall guys",
    "preferred_game_type": "Platformer",
    "ai_suggestion": "Based on your preference for platformer games and enjoyment of Fall Guys, here are five game recommendations:\n\n1. Super Mario Odyssey - a popular and fun platformer game on the Nintendo Switch.\n2. Ori and the Will of the Wisps - a visually stunning and challenging platformer game available on multiple platforms.\n3. Celeste - a critically acclaimed and highly awarded platformer game with a touching story and beautiful design.\n4. Hollow Knight - a challenging and atmospheric platformer game with a deep and immersive world to explore.\n5. Rayman Legends - a colorful and engaging platformer game with a great emphasis on co-op and multiplayer gameplay.",
    "createdAt": "2023-05-12T13:22:38.603Z"
  },
  {
    "_id": "645e3ce9d714970cbba7d2b4",
    "enjoyed_games": "Counter Strike 1.6 and Metin 2",
    "preferred_game_type": "Action-Adventure",
    "ai_suggestion": "Based on the information provided, some game recommendations for Action-Adventure games could be:\n\n1. Assassin's Creed series\n2. Tomb Raider series\n3. Uncharted series\n4. Batman: Arkham series\n5. Prince of Persia series",
    "createdAt": "2023-05-12T13:19:37.297Z"
  }
]
```



## Challenges
- Prior to working on this project, my exposure to NodeJS and Docker was minimal. As a result, the process of gaining experience in these areas proved to be challenging. However, I am confident that I have made significant progress in these domains.
- I had prior experience using GitHub, but I hadn't collaborated on a repository with 12 individuals simultaneously. Initially, I found it difficult to keep track of the numerous branches and their progression in an organized manner. However, as I gained more experience, it became less complicated.