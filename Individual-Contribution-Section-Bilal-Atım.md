## Member
Name: [Bilal Atım](https://github.com/bounswe/bounswe2023group5/wiki/Bilal-At%C4%B1m)
<br>
Group: 5


## Contributions 
<blockquote>
<details><summary>Week 7 (13.04.23 - 19.04.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting  | Discussion | [#7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023) | 1 hour 30 mins|
| Learning How To Use Git Effectively | Research | [#135](https://github.com/bounswe/bounswe2023group5/issues/135) | 3 hours |
</ul>
</details>

<details><summary>Week 8 (20.04.23 - 26.04.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Learning Docker and Swagger| Research | [#136](https://github.com/bounswe/bounswe2023group5/issues/136) | 4 hours |
| Learning NodeJS | Research | [#137](https://github.com/bounswe/bounswe2023group5/issues/137) | 3 hours |
| Search For A Sample API| Research | [#138](https://github.com/bounswe/bounswe2023group5/issues/138) | 3 hours |

</ul>
</details>

<details><summary>Week 9 (27.04.23 - 03.05.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting | Discussion | [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | 2 hours|
| Learning JavaScript | Resarch | [#151](https://github.com/bounswe/bounswe2023group5/issues/151) | 3 hours |
| Learning CSS And CSS Flexbox | Resarch | [#152](https://github.com/bounswe/bounswe2023group5/issues/152) | 3 hours |
| Learning React And React Router | Resarch | [#153](https://github.com/bounswe/bounswe2023group5/issues/153) | 3 hours |



</ul>
</details>

<details><summary>Week 10 (04.05.23 - 10.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting | Discussion | [#9](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%239-Notes-04.05.2023) | 2 hours|
| Writing Practice App Frontend Documentation | Documentation | [#209](https://github.com/bounswe/bounswe2023group5/issues/209) | 4 hours|
| Creating The NavBar Component For Practice App | Feature | [#227](https://github.com/bounswe/bounswe2023group5/issues/227) | 7 hours|
| Implementing a Post Endpoint | Feature | [#224](https://github.com/bounswe/bounswe2023group5/issues/224) | 4 hours|
| Implementing a Get Endpoint | Feature | [#223](https://github.com/bounswe/bounswe2023group5/issues/223) | 4 hours|
| Creating the Schema of MongoDb GameByGenre Collection | Feature | [#310](https://github.com/bounswe/bounswe2023group5/pull/310) | 3 hour|
| Creating GameByGenre Frontend Page | Feature | [#314](https://github.com/bounswe/bounswe2023group5/pull/314) | 3 hours|


</ul>
</details>

<details><summary>Week 11 (11.05.23 - 17.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting | Discussion | [#10](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%2310-Notes-11.05.2023) | 1 hour 30 mins|
| Creating Individual Contribution Section for Milestone Report | Documentation | [#327](https://github.com/bounswe/bounswe2023group5/issues/327) | 4 hours|
| Writing Challeges We Met As A Team To The Report | Documentation | [#353](https://github.com/bounswe/bounswe2023group5/issues/353) | 2 hours|
| Creating a Documentation Page for Game By Category API | Documentation | [#349](https://github.com/bounswe/bounswe2023group5/issues/349) | 2 hours|
| Writing Unit Tests For GameByCategory Endpoints | Test | [#312](https://github.com/bounswe/bounswe2023group5/issues/312) | 4 hours|

</ul>
</details>
</blockquote>

## Third Party APIs
[RAWG Video Games Database API](https://rawg.io/apidocs)
* More than 350,000 games for 50 platforms including mobiles.
* Rich metadata: tags, genres, developers, publishers, individual creators, official websites, release dates, Metacritic ratings.
* Where to buy: links to digital distribution services
* Similar games based on visual similarity.
* Player activity data: Steam average playtime and RAWG player counts and ratings.
* Actively developing and constantly getting better by user contribution and our algorithms. 

I'm utilizing one endpoint from the [RAWG Video Games Database API](https://rawg.io/apidocs). The purpose of my page is to display informations about the games based on the given genre.

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> GET: Category </h3>
     Searches information about the games based on the given genre.<br>
     <b>route:</b> <i>https://api.rawg.io/api/genres/{genreID}?key={RAWG_API_KEY}
</blockquote>

For the api doc, you can check [here](https://api.rawg.io/docs/).

## Created API Functions
 <blockquote> 
<h3> POST: Insert Games Based on Genre</h3>
      Allows users to search for the games based on their genre choice from RAWG Video Games's database. Users can input the genre in the request body, and the endpoint will issue a request to url(https://api.rawg.io/api/genres/{genreID}?key={RAWG_API_KEY}) of the RAWG Video Games API to obtain the informations about genre. These informations are then stored in the database together with the user's email address and category provided in the request body.<br>
     <b>route:</b> <i>api/v1/games/genre
</blockquote>

<blockquote>
<h3> GET: Get GamesByGenre Responses via Email </h3>
     Allows users to access a chronologically ordered list of the games(based on the genre) they have previously searched. Accomplishes that by querying the database with the user's email address, which is provided in the request as a query parameter<br>
     <b>route:</b> <i>api/v1/games/genre
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Games-By-Genre).

## Unit Tests
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /genre
These tests are responsible for ensuring that the API endpoint POST /api/v1/games/genre works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

#### Test Cases:
  - Case 1: When correct data is provided, it should return status code 201 and a success message
```javascript
    test("should respond with status code 201 and a success message in json with correct data  ", async function () {
    const response = await request(app).post(url).send(correctPostData);

    expect(response.status).toEqual(201);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("success");
    expect(response.body.message).toEqual(
      "Games by genre info is inserted into DB successfully"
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
  - Case 3: When genre field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
    test("should respond with status code 400 and a error message in json with missing Genre", async function () {
    const response = await request(app).post(url).send(missingGenreData);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```
 - Case 4: When wrong genre is provided, it should return status code 400 and an error message stating that no category found, please check the correct parameters.
```javascript
    test("should respond with status code 400 and a error message in json with wrong genre", async function () {
    const response = await request(app).post(url).send(wrongGenre);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "No genre found, please check the correct parameters."
    );
  });
  
```

### GET /genre
These test are responsible for ensuring that the API endpoint GET /api/v1/games/genre works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and game genres from the database if a registered user's email address is provided. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
- Case 1: When a registered user's email is provided, it should return status code 200 and previous responses that is made to /genre endpoint that is associated with that user's email address. 
```javascript
    test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body[0].user_email).toBeDefined();
    expect(response.body[0].genre_id).toBeDefined();
    expect(response.body[0].genre_name).toBeDefined();
    expect(response.body[0].genre_slug).toBeDefined();
    expect(response.body[0].games_count).toBeDefined();
    expect(response.body[0].image_background).toBeDefined();
    expect(response.body[0].game_description).toBeDefined();
    expect(response.body[0].user_email).toBeDefined();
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
### Third Party Api Sample Call(GET https://api.rawg.io/api/genres/4?key=${process.env.RAWG_API_KEY})

#### Response
```json
[
    {
    "genre_id": 4
    "genre_name": "Action"
    "games_count": 172448
    "image_background": "https://media.rawg.io/media/games/7cf/7cfc9220b401b7a300e409e539c9afd5.jpg"
    "game_description": "The action game is a genre that includes fights, puzzles, and strategies emphasizing coordination and reaction. It includes a large variety of sub-genres like fighting, beat &#39;em ups, shooters, survivals, mazes, and platforms; sometimes even multiplayer online battles and real-time strategies. Usually, the player performs as the protagonist with its unique abilities; some games add power-ups along the way. The character aims to complete levels, collect items, avoid obstacles, and battle against antagonists. It&#39;s necessary to avoid severe injuries during fights; if the health bar goes low, the player loses. Some games have an unbeatable number of enemies, and the only goal is to maximize score and survive for as long as possible. There might be a boss enemy who appears at the last level; he has unique abilities and a longer health bar. Pong is one of the first action games, released in 1972; the latest include Battlefield, Assasin&#39;s Creed, Fortnite and Dark Souls."
    "user_email": "bilal@gmail"
    }
]
```

### Practice App Api Sample Post Call(POST /api/v1/games/genre)

#### Request
```json
{
    "genreID": 4,
    "userEmail":"bilal@gmail"
}
```

#### Response
```json
{
    "status": "success",
    "message": "Games by genre info is inserted into DB successfully"
}
```


### Practice App Api Sample Get Call(GET /api/v1/games/genre?userEmail=test@email.com)

#### Response
```json
[
    {
    "genre_id": 4
    "genre_name": "Action"
    "genre_slug": "action"
    "games_count": 172448
    "image_background": "https://media.rawg.io/media/games/7cf/7cfc9220b401b7a300e409e539c9afd5.jpg"
    "game_description": "The action game is a genre that includes fights, puzzles, and strategies emphasizing coordination and reaction. It includes a large variety of sub-genres like fighting, beat &#39;em ups, shooters, survivals, mazes, and platforms; sometimes even multiplayer online battles and real-time strategies. Usually, the player performs as the protagonist with its unique abilities; some games add power-ups along the way. The character aims to complete levels, collect items, avoid obstacles, and battle against antagonists. It&#39;s necessary to avoid severe injuries during fights; if the health bar goes low, the player loses. Some games have an unbeatable number of enemies, and the only goal is to maximize score and survive for as long as possible. There might be a boss enemy who appears at the last level; he has unique abilities and a longer health bar. Pong is one of the first action games, released in 1972; the latest include Battlefield, Assasin&#39;s Creed, Fortnite and Dark Souls."
    "user_email": "test@email.com"
    "createdAt": "2023-05-11T21:03:25.916+00:00"
    }
]
```



## Challenges

I faced with 3 main challenges. The first challenge is about using mongodb. Beforehand, I did not have much experience with mongo 
db and non-relational databases. So I spent some to understand the concept of non-relational databases. Then, while I working on mongo I realized that deploying a database to aws is easy with mongo atlas. So I decided to also learn about mongo atlas and how to deploy a database to aws. The second challenge is about testing. Prior to this project I did not write any test to an endpoint. So, first I tried to understand how to write unit tests. Then I learned about Jest and Supertest modules which is used to test nodejs endpoints. The last challenge is about git. I had some prior experience with git but I do have some experience with merge conflicts. I read some information about merge conflicts and how to solve them. I realized that it is easily done with using github. Otherwise resolving with git commands is harder. 