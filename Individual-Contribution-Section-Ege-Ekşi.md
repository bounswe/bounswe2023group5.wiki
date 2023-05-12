## Contributions
<blockquote>
<details><summary>Week 8</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
</ul>
</details>
<details><summary>Week 9</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
| Learning React | Research | [#166](https://github.com/bounswe/bounswe2023group5/issues/166) | 3 hours |
| Learning CSS And Flexbox | Research | [#167](https://github.com/bounswe/bounswe2023group5/issues/167) | 3 hours |
| Creating The JSONViewer Component | Feature | [#172](https://github.com/bounswe/bounswe2023group5/issues/172) | 6 hours |
| Change the Styles of the JsonViewer Component | Design | [#184](https://github.com/bounswe/bounswe2023group5/issues/184) | 2 hours |
| Adding Meeting Notes #9 | Documentation | [#168](https://github.com/bounswe/bounswe2023group5/issues/168) | 2 hours |
</ul>
</details>
<details><summary>Week 10</summary>
<ul>

| Description | Type of Work | Issue | Time Spent
| --- | --- | --- | --- |
| Fixing the Unique Key Warning in JsonViewer Component | Bug | [#199](https://github.com/bounswe/bounswe2023group5/issues/199) | 1 hour |
| Enhancement Request for JSONViewer Component: Updating on Form Submit and Page Change | Research | [#219](https://github.com/bounswe/bounswe2023group5/issues/219) | 1 hour |
| Implementing a Post Endpoint for Practice App | Feature | [#246](https://github.com/bounswe/bounswe2023group5/issues/246) | 4 hours |
| Implementing a Get Endpoint for Practice App | Feature | [#247](https://github.com/bounswe/bounswe2023group5/issues/247) | 2 hours |
| Creating the Schema of MongoDb YugiohCard Collection | Feature | [#247](https://github.com/bounswe/bounswe2023group5/issues/247) | 1 hour |
| Creating YugiohCard Frontend Page | Feature | [#269](https://github.com/bounswe/bounswe2023group5/issues/269) | 2 hours |
| Creating Unit Test For YugiohCard endpoint | Feature | [#270](https://github.com/bounswe/bounswe2023group5/issues/270) | 2 hours |
| Creating a Documentation Page for YugiohCard API | Documentation | [#287](https://github.com/bounswe/bounswe2023group5/issues/287) | 1 hour |
| Creating Individual Contribution Section for Milestone Report: Ege Ekşi | Documentation | [#331](https://github.com/bounswe/bounswe2023group5/issues/331) | 3 hours |
</ul>
</details>
</blockquote>

## Third Party APIs
Yu-Gi-Oh! API is an API for searching information about Yugioh cards , made by YGOPRODeck , a Yugioh community. Here is a guide on how to use the endpoint I am utilizing for the practice app: [Yugioh API](https://ygoprodeck.com/api-guide/). The purpose of my page is to display the information about a Yugioh card to users.

<h3> Utilized endpoint </h3>

   <blockquote> 
<h3> GET: Card Information </h3>
     Searches YugiohAPI for cards which satisfy given criterias.<br>
     <b>route:</b> <i>https://db.ygoprodeck.com/api/v7/cardinfo.php
</blockquote>

## Created API Functions
 <blockquote> 
<h3> POST: YugiohCardPOST </h3>
      Allows users to search for the information about a Yugioh card of their choice from YGOPRODeck's database of Yugioh cards. Users can input the name of the yugioh card in the request body, and the endpoint will issue a request to the Card Information endpoint of the Yugioh API to obtain the information about the card. The card informations are then stored in the database together with the user's email address provided in the request body.<br>
     <b>route:</b> <i>api/v1/games/yugiohcard
</blockquote>

<blockquote>
<h3> GET: YugiohCardGET </h3>
     Allows users to access a chronologically ordered list of the card informations they have previously searched. Accomplishes that by querying the database with the user's email address, which is provided in the request as a query parameter<br>
     <b>route:</b> <i>api/v1/games/yugiohcard
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Yugioh-Card).

## Unit Tests
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /yugiohcard
These tests are responsible for ensuring that the API endpoint POST /api/v1/games/yugiohcard works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

#### Test Cases:
  - Case 1: When correct data is provided, it should return status code 201 and a success message
```javascript
   test("should respond with status code 201 and a success message in json with correct data  ", async function () {
        const response = await request(app).post(url).send(correctPostData);

        expect(response.status).toEqual(201);
        expect(response.headers["content-type"]).toMatch(/json/);
        expect(response.body.status).toEqual("success");
        expect(response.body.message).toEqual(
            "Yugioh card info is inserted to database successfully"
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
  - Case 3: When card name field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
    test("should respond with status code 400 and a error message in json with missing category", async function () {
        const response = await request(app).post(url).send(missingNameData);

        expect(response.status).toEqual(400);
        expect(response.headers["content-type"]).toMatch(/json/);
        expect(response.body.status).toEqual("Error");
        expect(response.body.message).toEqual(
            "You should provide all the necessary fields"
        );
    });
```
 - Case 4: When card name that does not exist in the YGOPRODeck database, it should return status code 400 and an error message stating that an error occured.
```javascript
    test("should respond with status code 400 and a error message in json with wrong category", async function () {
        const response = await request(app).post(url).send(wrongName);

        expect(response.status).toEqual(400);
        expect(response.headers["content-type"]).toMatch(/json/);
        expect(response.body.status).toEqual("Error");
        expect(response.body.message).toEqual(
            "An error occured!"
        );
    });
  
```

### GET /yugiohcard
These test are responsible for ensuring that the API endpoint GET /api/v1/games/yugiohcard works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and card informations from the database if a registered user's email address is provided, otherwise it should return a not found error message. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
- Case 1: When a registered user's email is provided, it should return status code 200 and all card informations associated with that user's email address. 
```javascript
 test("should respond with status code 200 and a success message in json with correct data  ", async function () {
        const response = await request(app).get(registeredUserUrl);
        expect(response.status).toEqual(200);
        expect(response.headers["content-type"]).toMatch(/json/);
        expect(response.body.length).toEqual(3);
        expect(response.body[0].user_email).toBeDefined();
        expect(response.body[0].card_id).toBeDefined();
        expect(response.body[0].card_name).toBeDefined();
        expect(response.body[0].card_type).toBeDefined();
    });

```
 - Case 2: When a non-registered user's email is provided, it should return status code 200 but the response body should be an empty list , as there is no card information associated with that user's email address.
```javascript
    test("should return an empty array with a non registered user email ", async function () {
        const response = await request(app).get(nonRegisteredUserUrl);

        expect(response.status).toEqual(200);
        expect(response.headers["content-type"]).toMatch(/json/);
        expect(response.body.length).toEqual(0);
    });
```
## Sample Calls

POST /api/v1/games/yugiohcard HTTP/1.1 <br>
Host: localhost:3001 <br>
Content-Type: application/json <br>
```json
{
    "card_name" : "Dark Magician" ,
    "userEmail" : "john@mail.com"
}
```
HTTP/1.1 201 OK <br>
Content-Type: application/json <br>
```json
{
    "status": "success",
    "message": "Yugioh card info is inserted to database successfully"
}
```
GET /api/v1/games/yugiohcard?userEmail=john@mail.com HTTP/1.1 <br>
Host: localhost:3001 <br> <br>

HTTP/1.1 200 OK <br>
Content-Type: application/json <br>
```json
[
    {
        "card_id": "46986421",
        "card_name": "Dark Magician",
        "card_type": "Normal Monster",
        "user_email": "john@mail.com",
        "createdAt": "2023-05-11T18:24:37.285Z"
    }
]
```


## Challenges
* Learning React and CSS/Flexbox was challenging as I had no prior experience with these technologies.
* I had limited experience with Git and learning more about Git can be considered as a challenge.
* Resolving the unique key warning issue in the JSONViewer component required debugging and restructuring of the code.