## Contributions 
<blockquote>
<details><summary>Week 7 (13.04.23 - 19.04.23 <b>Mostly Spring Break</b>) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#7](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%237-18.04.2023) | Discussion | - | 1 hour 30 mins|
| Learning How To Use Git Effectively | Research| [#142](https://github.com/bounswe/bounswe2023group5/issues/142) | 4 hours|
</ul>
</details>

<details><summary>Week 8 (20.04.23 - 26.04.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Research about NodeJS and Learning The Basics| Research | [#140](https://github.com/bounswe/bounswe2023group5/issues/140) | 5 hours|
| Research about Docker and Looking For Some Fundamental Commands| Research | [#141](https://github.com/bounswe/bounswe2023group5/issues/141) | 1 hours 30 mins|
| Searching For API Candidates to Use In Our Practice App| Research | [#139](https://github.com/bounswe/bounswe2023group5/issues/139) | 4 hours|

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
| Attending Weekly Team Meeting #9 | Discussion | [#168](https://github.com/bounswe/bounswe2023group5/issues/168) | 1 hour 45 mins|
| Implementing a Post Endpoint for Practice App | Feature | [#204](https://github.com/bounswe/bounswe2023group5/issues/204) | 5 hours|

</ul>
</details>

<details><summary>Week 11 (11.05.23 - 17.05.23) </summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting #10| Discussion | - | 1 hour 30 mins|
| Implementing a Get Endpoint for Practice App | Feature | [#205](https://github.com/bounswe/bounswe2023group5/issues/205) | 4 hours|
| Creating Games Played On Windows Frontend Page for Practice App | Feature | [#245](https://github.com/bounswe/bounswe2023group5/issues/245) | 1 hour|
| Writing Unit Tests For /user Endpoints | Test | [#365](https://github.com/bounswe/bounswe2023group5/issues/365) | 2 hours |
| Creating a Documentation Page for Game By User API | Documentation | [#297](https://github.com/bounswe/bounswe2023group5/issues/297) | 2 hours |
| Preparing "Docker Instructions" Part of the Milestone Report | Documentation | [#359](https://github.com/bounswe/bounswe2023group5/issues/359) | 2 hours |
| Creating Individual Contribution Section for Milestone Report | Documentation | [#358](https://github.com/bounswe/bounswe2023group5/issues/358) | 4 hours |
| Dockerizing the App | Feature | [#208](https://github.com/bounswe/bounswe2023group5/issues/208) | 6 hours |
| Deploying the App | Feature | [#262](https://github.com/bounswe/bounswe2023group5/issues/262) | 6 hours |
</ul>
</details>
</blockquote>

## Third Party APIs
SteamWebApi is an API that gives different informations about games and user in Steam. For the practice app, I'm utilizing one endpoint from the [SteamWeb API](https://developer.valvesoftware.com/wiki/Steam_Web_API). The purpose of my page is to display the games that are owned by the account the user have searched for.

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> GET: GetOwnedGames </h3>
     GetOwnedGames returns a list of games a player owns along with some playtime information, if the profile is publicly visible. Private, friends-only, and other privacy settings are not supported unless you are asking for your own personal details (ie the WebAPI key you are using is linked to the steamid you are requesting). <br>
     <b>route:</b> <i>https://opencritic-api.p.rapidapi.com/games/search
</blockquote>

For a detailed documentation, you can check [here](https://developer.valvesoftware.com/wiki/Steam_Web_API).

## Created API Functions
 <blockquote> 
<h3> POST: Insert Owned Games </h3>
      Allows users to search for the games for a user of their choice from Steam's database of game reviews. Users can input the minimum playtime on Windows of the game in the request body, and the endpoint will issue a request to the GetOwnedGames endpoint of the SteamWeb API to obtain the games of the user. Subsequently, the endpoint filters those results by the given minimum playtime. The games are then stored in the database together with the user's email address provided in the request body.<br>
     <b>route:</b> <i>api/v1/games/user
</blockquote>

<blockquote>
<h3> GET: Get Owned Games By Email </h3>
     Allows users to access a chronologically ordered list of the games they have previously searched. Accomplishes that by querying the database with the user's email address, which is provided in the request as a query parameter<br>
     <b>route:</b> <i>api/v1/games/user
</blockquote>

For a detailed documentation, visit [this page](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Game-Reviews).

## Unit Tests
For the unit tests JEST framework is used. Regarding the use of JEST framework for unit tests, it is worth noting that this approach allows for a more robust and comprehensive testing process. By implementing various tests, covering each possible scenario, we can ensure that the code is functioning as expected under different conditions and inputs.

### POST /user
These tests are responsible for ensuring that the API endpoint POST /api/v1/games/user works correctly when valid data is provided in the request body. It should return a HTTP status code of 201 stating some database objects are created and a success message if all necessary fields are provided.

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
  - Case 3: When steamid field is missing, it should return status code 400 and an error message stating that all necessary fields should be provided.

```javascript
    test("should respond with status code 400 and a error message in json with missing steamid", async function () {
    const response = await request(app).post(url).send(missingSteamidData);
    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```

### GET /user
These test are responsible for ensuring that the API endpoint GET /api/v1/games/user works correctly when valid data is provided in the query parameter. It should return a HTTP status code of 200 and game reviews from the database if a registered user's email address is provided, otherwise it should return a not found error message. To be able to test the GET endpoint, first some seed data is created, upon completion of the tests this data is removed in order not to leave dirty data in the database.

#### Test Cases:
 - Case 1: When a non-registered user's email is provided, it should return status code 404 and a not found error message.
```javascript
    test("should return a not found error with a non registered user email ", async function () {
    const response = await request(app).get(nonRegisteredUserUrl);
    expect(response.status).toEqual(404);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.message).toEqual("There is no game that you've searched for its reviews before");
  });
```
## Sample Calls
### Sample Call to SteamWeb API GET .../GetOwnedGames
  - Request
```javascript
 {
  method: 'GET',
  url: 'hhttp://api.steampowered.com/IPlayerService/GetOwnedGames/v0001/',
  params: {
    key: '5664356',
    steamid: '76561198310035929',
    format: 'json'
  }
}
```
- Response
```json
 {
    "response": {
        "game_count": 117,
        "games": [
            {
                "appid": 10,
                "playtime_forever": 84,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 84,
                "rtime_last_played": 1664529811
            },
            {
                "appid": 80,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 100,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 20,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 50,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 70,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 130,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 220,
                "playtime_forever": 821,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1534236352
            },
            {
                "appid": 340,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 280,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 360,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 320,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 380,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 400,
                "playtime_forever": 153,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1511705104
            },
            {
                "appid": 420,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 35700,
                "playtime_forever": 83,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 83,
                "rtime_last_played": 1669889528
            },
            {
                "appid": 41500,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 550,
                "playtime_forever": 357,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 75,
                "rtime_last_played": 1651595322
            },
            {
                "appid": 34030,
                "playtime_forever": 151,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1471894120
            },
            {
                "appid": 22380,
                "playtime_forever": 880,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1532083872
            },
            {
                "appid": 620,
                "playtime_forever": 1447,
                "playtime_windows_forever": 274,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1576274257
            },
            {
                "appid": 105600,
                "playtime_forever": 9112,
                "playtime_windows_forever": 2276,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 151,
                "rtime_last_played": 1676120173
            },
            {
                "appid": 20920,
                "playtime_forever": 329,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1492939140
            },
            {
                "appid": 107100,
                "playtime_forever": 82,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 82,
                "rtime_last_played": 1678820023
            },
            {
                "appid": 72850,
                "playtime_forever": 16590,
                "playtime_windows_forever": 369,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 70,
                "rtime_last_played": 1598511537
            },
            {
                "appid": 214170,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 49520,
                "playtime_forever": 2755,
                "playtime_windows_forever": 756,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1569960846
            },
            {
                "appid": 200710,
                "playtime_forever": 760,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1537200850
            },
            {
                "appid": 219780,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 220240,
                "playtime_forever": 695,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1476196928
            },
            {
                "appid": 214510,
                "playtime_forever": 763,
                "playtime_windows_forever": 2,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1567588280
            },
            {
                "appid": 227300,
                "playtime_forever": 174,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1542461186
            },
            {
                "appid": 238960,
                "playtime_2weeks": 454,
                "playtime_forever": 122257,
                "playtime_windows_forever": 10647,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 7279,
                "rtime_last_played": 1683883250
            },
            {
                "appid": 35720,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 242760,
                "playtime_forever": 345,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1566658451
            },
            {
                "appid": 248820,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 218620,
                "playtime_forever": 110,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1476624432
            },
            {
                "appid": 219990,
                "playtime_forever": 4786,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1544876612
            },
            {
                "appid": 226840,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 278360,
                "playtime_forever": 226,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1561557444
            },
            {
                "appid": 285160,
                "playtime_forever": 182,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 182,
                "rtime_last_played": 1662892573
            },
            {
                "appid": 286160,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 274190,
                "playtime_forever": 808,
                "playtime_windows_forever": 798,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 10,
                "rtime_last_played": 1655372754
            },
            {
                "appid": 237930,
                "playtime_forever": 168,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1469620347
            },
            {
                "appid": 310560,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 317400,
                "playtime_forever": 840,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1531940904
            },
            {
                "appid": 319910,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 203160,
                "playtime_forever": 595,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1519322805
            },
            {
                "appid": 221380,
                "playtime_forever": 1683,
                "playtime_windows_forever": 353,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 5,
                "rtime_last_played": 1614432758
            },
            {
                "appid": 261640,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 730,
                "playtime_forever": 95739,
                "playtime_windows_forever": 39273,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 54959,
                "rtime_last_played": 1682635728
            },
            {
                "appid": 333600,
                "playtime_forever": 94,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 94,
                "rtime_last_played": 1677166279
            },
            {
                "appid": 362890,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 365720,
                "playtime_forever": 1,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 1,
                "rtime_last_played": 1592314999
            },
            {
                "appid": 322330,
                "playtime_forever": 16,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 16,
                "rtime_last_played": 1665774644
            },
            {
                "appid": 230230,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 373420,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 385800,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 395170,
                "playtime_forever": 317,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 142,
                "rtime_last_played": 1663594212
            },
            {
                "appid": 391540,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 412830,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 413150,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 413410,
                "playtime_forever": 10,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 10,
                "rtime_last_played": 1659297058
            },
            {
                "appid": 413420,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 420110,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 391220,
                "playtime_forever": 1139,
                "playtime_windows_forever": 1139,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1572704994
            },
            {
                "appid": 453480,
                "playtime_forever": 6357,
                "playtime_windows_forever": 304,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 4280,
                "rtime_last_played": 1630920917
            },
            {
                "appid": 491950,
                "playtime_forever": 354,
                "playtime_windows_forever": 193,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 161,
                "rtime_last_played": 1628695564
            },
            {
                "appid": 541570,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 555220,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 555950,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 578080,
                "playtime_forever": 7510,
                "playtime_windows_forever": 7510,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1664630878
            },
            {
                "appid": 602520,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 219640,
                "playtime_forever": 143,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 13,
                "rtime_last_played": 1646653336
            },
            {
                "appid": 632360,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 633060,
                "playtime_forever": 238,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 238,
                "rtime_last_played": 1628854669
            },
            {
                "appid": 646570,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 305050,
                "playtime_forever": 778,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1561832503
            },
            {
                "appid": 323580,
                "playtime_forever": 425,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1561029965
            },
            {
                "appid": 698780,
                "playtime_forever": 115,
                "playtime_windows_forever": 73,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 32,
                "rtime_last_played": 1601304697
            },
            {
                "appid": 567640,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 435150,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 8980,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 729040,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 743390,
                "playtime_forever": 191,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 191,
                "rtime_last_played": 1665306062
            },
            {
                "appid": 368230,
                "playtime_forever": 760,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1562411726
            },
            {
                "appid": 819030,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 57300,
                "playtime_forever": 45,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 16,
                "rtime_last_played": 1643886814
            },
            {
                "appid": 239200,
                "playtime_forever": 1,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 1,
                "rtime_last_played": 1643729358
            },
            {
                "appid": 825630,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 750920,
                "playtime_forever": 334,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 334,
                "rtime_last_played": 1656681551
            },
            {
                "appid": 365450,
                "playtime_forever": 23,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 23,
                "rtime_last_played": 1682666258
            },
            {
                "appid": 899970,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 222880,
                "playtime_forever": 468,
                "playtime_windows_forever": 412,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 56,
                "rtime_last_played": 1646652695
            },
            {
                "appid": 930910,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 945360,
                "playtime_forever": 214,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 214,
                "rtime_last_played": 1610744594
            },
            {
                "appid": 96000,
                "playtime_forever": 204,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1561978536
            },
            {
                "appid": 231430,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 893180,
                "playtime_forever": 144,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 144,
                "rtime_last_played": 1667035490
            },
            {
                "appid": 44350,
                "playtime_forever": 1671,
                "playtime_windows_forever": 1064,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 1584883909
            },
            {
                "appid": 690640,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 1150690,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 1113000,
                "playtime_forever": 7572,
                "playtime_windows_forever": 505,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 7067,
                "rtime_last_played": 1659971175
            },
            {
                "appid": 1289310,
                "playtime_forever": 83,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 83,
                "rtime_last_played": 1604744380
            },
            {
                "appid": 1293230,
                "playtime_forever": 34,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 34,
                "rtime_last_played": 1669629209
            },
            {
                "appid": 1350650,
                "playtime_forever": 500,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 500,
                "rtime_last_played": 1678523055
            },
            {
                "appid": 1406990,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 245170,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 787480,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 1158850,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 1687950,
                "playtime_forever": 1734,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 1734,
                "rtime_last_played": 1678812636
            },
            {
                "appid": 239140,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 204450,
                "playtime_forever": 285,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 285,
                "rtime_last_played": 1643885821
            },
            {
                "appid": 346110,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 407530,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 493540,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            },
            {
                "appid": 1144770,
                "playtime_forever": 0,
                "playtime_windows_forever": 0,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "rtime_last_played": 0
            }
        ]
    }
}
```

### Sample Call  Implemented API Function POST .../api/v1/games/user
 - Request
```json
   {
    "userEmail": "test@email.com",
    "steamid": "76561198310035929"
    "minPlaytime": "100"
   }
```
 - Response
```json 
   {
    "status": "success",
    "message": "Games are inserted to database successfully"
   }
```
### Sample Call Implemented API Function GET .../api/v1/games/user?userEmail=test@email.com
 - Response
```json 
  [
    {
        "user_email": "test@email.com",
        "games": [
            {
                "game_id": 238960,
                "playtime": 2037,
                "playtime_on_windows": 177,
                "_id": "645ea333b54cef6e634189a8"
            },
            {
                "game_id": 730,
                "playtime": 1595,
                "playtime_on_windows": 654,
                "_id": "645ea333b54cef6e634189a9"
            },
            {
                "game_id": 578080,
                "playtime": 125,
                "playtime_on_windows": 125,
                "_id": "645ea333b54cef6e634189aa"
            }
        ],
        "createdAt": "2023-05-12T20:36:03.383Z"
    }
]
```

## Challenges
In this project, I've encountered some challenges. Firstly, I wasn't familiar with the Javascript and writing unit tests. I also haven't used non sql database before. Secondly, the whole group had hard time in understanding the description of the project, we couldn't come to a mutual understanding for a long time, ended up having a lot of meetings to make sure we were on the same page and this kept us from even starting to the project. Due to this delays, we had to do everything almost at the last moment and it was very stressful. To address these challenges in future projects, it would be important to carefully evaluate the choices we will do regarding the technologies we will use considering the team's expertise and project requirements. Additionally, we shouldn't hesitate to ask many questions to ensure everyone understands the project objectives and timeline, which can help avoid delays and prevent a last-minute rush to complete the project.