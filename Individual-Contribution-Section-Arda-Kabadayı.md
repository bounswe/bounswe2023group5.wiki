## Member
Name: [Arda Kabadayı](https://github.com/bounswe/bounswe2023group5/wiki/Arda-Kabaday%C4%B1)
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
| Learning Docker and Swagger| Research | [#122](https://github.com/bounswe/bounswe2023group5/issues/122) | 4 hours|
| Learning NodeJS | Research | [#132](https://github.com/bounswe/bounswe2023group5/issues/132) | 3 hours|
| Search For A Sample API| Research | [#133](https://github.com/bounswe/bounswe2023group5/issues/133) | 3 hours|

</ul>
</details>

<details><summary>Week 9 (27.04.23 - 03.05.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | - | 2 hours|

</ul>
</details>

<details><summary>Week 10 (04.05.23 - 10.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#9](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%239-Notes-04.05.2023) | Discussion | - | 2 hours|
| Setting Up Back-End Environment for Practice App  | Feature | [#156](https://github.com/bounswe/bounswe2023group5/issues/158) | 6 hours|
| Creating a Remote Database in Aws | Feature | [#159](https://github.com/bounswe/bounswe2023group5/issues/159) | 2 hours|
| Implementing a Post Endpoint | Feature | [#170](https://github.com/bounswe/bounswe2023group5/issues/170) | 4 hours|
| Implementing a Get Endpoint | Feature | [#171](https://github.com/bounswe/bounswe2023group5/issues/171) | 3 hours|
| Creating the Schema of MongoDb GameByCategory Collection | Feature | [#173](https://github.com/bounswe/bounswe2023group5/issues/173) | 1 hour|
| Creating GameByCategory Frontend Page | Feature | [#230](https://github.com/bounswe/bounswe2023group5/issues/230) | 3 hours|
| Writing Unit Tests For GameByCategory Endpoints | Test | [#263](https://github.com/bounswe/bounswe2023group5/issues/263) | 4 hours|

</ul>
</details>

<details><summary>Week 11 (11.05.23 - 17.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#10](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%2310-Notes-11.05.2023)| Discussion | - | 1 hour 30 mins|
| Creating Individual Contribution Section for Milestone Report | Documentation | [#327](https://github.com/bounswe/bounswe2023group5/issues/327) | 4 hours|
| Writing Summary Of Practice App To The Report | Documentation | [#317](https://github.com/bounswe/bounswe2023group5/issues/317) | 2 hours|
| Creating a Documentation Page for Game By Category API | Documentation | [#306](https://github.com/bounswe/bounswe2023group5/issues/306) | 2 hours|
| Writing Summary Of Practice App To The Report | Documentation | [#317](https://github.com/bounswe/bounswe2023group5/issues/317) | 2 hours|
| Creating a Tag For Practice App | Feature | [#351](https://github.com/bounswe/bounswe2023group5/issues/351) | 1 hour|
| Creating Read Me For Backend | Documentation | [#354](https://github.com/bounswe/bounswe2023group5/issues/354) | 1 hours|



</ul>
</details>
</blockquote>

## Third Party APIs
[FreeToGame](https://www.freetogame.com/) is a platform that creates an ecosystem that brings all the best Free-to-Play Games and MMO Games into one place while rewarding gamers with free premium in-game loot, special offers and exclusive perks. They also have an api to list all the Free-to-Play Games and MMO Games. For the practice app, I'm utilizing one endpoint from the [FreeToGame API](https://www.freetogame.com/api-doc). The purpose of my page is to display informations about the games based on the given category.

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> GET: Category </h3>
     Searches information about the games based on the given category.<br>
     <b>route:</b> <i>https://www.freetogame.com/api/games?category=category_name
</blockquote>

For the api doc, you can check [here](https://www.freetogame.com/api-doc).

## Created API Functions
 <blockquote> 
<h3> POST: Insert Games Based on Category </h3>
      Allows users to search for the games based on their category choice from FreeToGame's database. Users can input the category in the request body, and the endpoint will issue a request to url(https://www.freetogame.com/api/games?category=category_name) of the FreeToGame API to obtain the informations about games. These informations are then stored in the database together with the user's email address and category provided in the request body.<br>
     <b>route:</b> <i>api/v1/games/category
</blockquote>

<blockquote>
<h3> GET: Get GamesByCategory Responses via Email </h3>
     Allows users to access a chronologically ordered list of the games(based on the category) they have previously searched. Accomplishes that by querying the database with the user's email address, which is provided in the request as a query parameter<br>
     <b>route:</b> <i>api/v1/games/category
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Game-By-Category).

## Unit Tests
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /category
These tests are responsible for ensuring that the API endpoint POST /api/v1/games/category works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

#### Test Cases:
  - Case 1: When correct data is provided, it should return status code 201 and a success message
```javascript
  test("should respond with status code 201 and a success message in json with correct data  ", async function () {
    const response = await request(app).post(url).send(correctPostData);
    expect(response.status).toEqual(201);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("success");
    expect(response.body.message).toEqual(
      "Games are inserted to database successfully"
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
  - Case 3: When category field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
     test("should respond with status code 400 and a error message in json with missing category", async function () {
    const response = await request(app).post(url).send(missingCategoryData);
    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```
 - Case 4: When wrong category is provided, it should return status code 400 and an error message stating that no category found, please check the correct parameters.
```javascript
     test("should respond with status code 400 and a error message in json with wrong category", async function () {
    const response = await request(app).post(url).send(wrongCategory);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "No category found, please check the correct parameters."
    );
  });
  
```

### GET /category
These test are responsible for ensuring that the API endpoint GET /api/v1/games/category works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and game informations from the database if a registered user's email address is provided. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
- Case 1: When a registered user's email is provided, it should return status code 200 and previous responses that is made to /category endpoint that is associated with that user's email address. 
```javascript
   test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(3);
    expect(response.body[0].user_email).toBeDefined();
    expect(response.body[0].game_id).toBeDefined();
    expect(response.body[0].name).toBeDefined();
    expect(response.body[0].thumbnail).toBeDefined();
    expect(response.body[0].short_description).toBeDefined();
    expect(response.body[0].platform).toBeDefined();
    expect(response.body[0].publisher).toBeDefined();
    expect(response.body[0].developer).toBeDefined();
    expect(response.body[0].release_date).toBeDefined();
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
### Third Party Api Sample Call(GET https://www.freetogame.com/api/games?category=superhero)

#### Response
```json
[
    {
        "id": 525,
        "title": "MultiVersus",
        "thumbnail": "https://www.freetogame.com/g/525/thumbnail.jpg",
        "short_description": "The Warner Bros lineup meets Smash in Player First Games’ MultiVersus.",
        "game_url": "https://www.freetogame.com/open/multiversus",
        "genre": "Fighting",
        "platform": "PC (Windows)",
        "publisher": "Warner Bros. Games",
        "developer": "Player First Games",
        "release_date": "2022-07-19",
        "freetogame_profile_url": "https://www.freetogame.com/multiversus"
    },
    {
        "id": 541,
        "title": "Marvel Snap",
        "thumbnail": "https://www.freetogame.com/g/541/thumbnail.jpg",
        "short_description": "A fast paced strategy card game set in the Marvel universe.",
        "game_url": "https://www.freetogame.com/open/marvel-snap",
        "genre": "Card Game",
        "platform": "PC (Windows)",
        "publisher": "Nuverse",
        "developer": "Second Dinner Studios, Inc.",
        "release_date": "2022-10-18",
        "freetogame_profile_url": "https://www.freetogame.com/marvel-snap"
    },
    {
        "id": 453,
        "title": "Gotham City Impostors",
        "thumbnail": "https://www.freetogame.com/g/453/thumbnail.jpg",
        "short_description": "A free to play multiplayer FPS that pits vigilantes dressed up like Batman against criminals dressed up like the Joker",
        "game_url": "https://www.freetogame.com/open/gotham-city-impostors",
        "genre": "Shooter",
        "platform": "PC (Windows)",
        "publisher": "Warner Bros. Interactive Entertainment",
        "developer": "Monolith Productions, Inc.",
        "release_date": "2012-08-31",
        "freetogame_profile_url": "https://www.freetogame.com/gotham-city-impostors"
    },
    {
        "id": 260,
        "title": "DC Universe Online",
        "thumbnail": "https://www.freetogame.com/g/260/thumbnail.jpg",
        "short_description": "A free-to-play, comics based MMORPG set in the popular DC Comics universe.",
        "game_url": "https://www.freetogame.com/open/dcuo",
        "genre": "MMORPG",
        "platform": "PC (Windows)",
        "publisher": "Daybreak Games",
        "developer": "Daybreak Games",
        "release_date": "2011-01-11",
        "freetogame_profile_url": "https://www.freetogame.com/dcuo"
    },
    {
        "id": 288,
        "title": "Champions Online",
        "thumbnail": "https://www.freetogame.com/g/288/thumbnail.jpg",
        "short_description": "A superhero MMORPG created by the same studio behind City of Heroes.",
        "game_url": "https://www.freetogame.com/open/champions-online",
        "genre": "MMORPG",
        "platform": "PC (Windows)",
        "publisher": "Perfect World Entertainment",
        "developer": "Cryptic Studios",
        "release_date": "2009-09-01",
        "freetogame_profile_url": "https://www.freetogame.com/champions-online"
    },
    {
        "id": 430,
        "title": "Urban Rivals",
        "thumbnail": "https://www.freetogame.com/g/430/thumbnail.jpg",
        "short_description": "A free to play browser based card-game with a high player base and comic-book inspired world!",
        "game_url": "https://www.freetogame.com/open/urban-rivals",
        "genre": "Card Game",
        "platform": "Web Browser",
        "publisher": "Boostr ",
        "developer": "Acute Mobile",
        "release_date": "2006-01-17",
        "freetogame_profile_url": "https://www.freetogame.com/urban-rivals"
    }
]
```

### Practice App Api Sample Post Call(POST /api/v1/games/category)

#### Request
```json
{
    "category":"superhero",
    "userEmail":"ardaka"
}
```

#### Response
```json
{
    "status": "success",
    "message": "Games are inserted to database successfully"
}
```


### Practice App Api Sample Get Call(GET /api/v1/games/category?userEmail=test@email.com)

#### Response
```json
[
    {
        "user_email": "test@email.com",
        "category": "superhero",
        "games": [
            {
                "game_id": 525,
                "name": "MultiVersus",
                "short_description": "The Warner Bros lineup meets Smash in Player First Games’ MultiVersus.",
                "platform": "PC (Windows)",
                "publisher": "Warner Bros. Games",
                "developer": "Player First Games",
                "release_date": "2022-07-19",
                "_id": "645e161dd8d8b9a3c1ce5929"
            },
            {
                "game_id": 541,
                "name": "Marvel Snap",
                "short_description": "A fast paced strategy card game set in the Marvel universe.",
                "platform": "PC (Windows)",
                "publisher": "Nuverse",
                "developer": "Second Dinner Studios, Inc.",
                "release_date": "2022-10-18",
                "_id": "645e161dd8d8b9a3c1ce592a"
            },
            {
                "game_id": 453,
                "name": "Gotham City Impostors",
                "short_description": "A free to play multiplayer FPS that pits vigilantes dressed up like Batman against criminals dressed up like the Joker",
                "platform": "PC (Windows)",
                "publisher": "Warner Bros. Interactive Entertainment",
                "developer": "Monolith Productions, Inc.",
                "release_date": "2012-08-31",
                "_id": "645e161dd8d8b9a3c1ce592b"
            },
            {
                "game_id": 260,
                "name": "DC Universe Online",
                "short_description": "A free-to-play, comics based MMORPG set in the popular DC Comics universe.",
                "platform": "PC (Windows)",
                "publisher": "Daybreak Games",
                "developer": "Daybreak Games",
                "release_date": "2011-01-11",
                "_id": "645e161dd8d8b9a3c1ce592c"
            },
            {
                "game_id": 288,
                "name": "Champions Online",
                "short_description": "A superhero MMORPG created by the same studio behind City of Heroes.",
                "platform": "PC (Windows)",
                "publisher": "Perfect World Entertainment",
                "developer": "Cryptic Studios",
                "release_date": "2009-09-01",
                "_id": "645e161dd8d8b9a3c1ce592d"
            },
            {
                "game_id": 430,
                "name": "Urban Rivals",
                "short_description": "A free to play browser based card-game with a high player base and comic-book inspired world!",
                "platform": "Web Browser",
                "publisher": "Boostr ",
                "developer": "Acute Mobile",
                "release_date": "2006-01-17",
                "_id": "645e161dd8d8b9a3c1ce592e"
            }
        ],
        "createdAt": "2023-05-12T10:34:05.643Z"
    }
]
```



## Challenges

I faced with 3 main challenges. The first challenge is about using mongodb. Beforehand, I did not have much experience with mongo 
db and non-relational databases. So I spent some to understand the concept of non-relational databases. Then, while I working on mongo I realized that deploying a database to aws is easy with mongo atlas. So I decided to also learn about mongo atlas and how to deploy a database to aws. The second challenge is about testing. Prior to this project I did not write any test to an endpoint. So, first I tried to understand how to write unit tests. Then I learned about Jest and Supertest modules which is used to test nodejs endpoints. The last challenge is about git. I had some prior experience with git but I do have some experience with merge conflicts. I read some information about merge conflicts and how to solve them. I realized that it is easily done with using github. Otherwise resolving with git commands is harder. 