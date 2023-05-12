
## Member
Name: [Ali Başaran](https://github.com/bounswe/bounswe2023group5/wiki/Ali-Başaran)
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
| Practice App: Learning NodeJS | Research | [#121](https://github.com/bounswe/bounswe2023group5/issues/121) | 6 hours |
| Practice App: Search For A Sample API| Research| [#147](https://github.com/bounswe/bounswe2023group5/issues/147) | 2 hours |
| Practice App: Learning Docker and Swagger | Research | [#148](https://github.com/bounswe/bounswe2023group5/issues/148) | 3 hours |
</ul>

</details>
<details><summary>Week 9 (27.04.23 - 03.05.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Attending Weekly Team Meeting [#8](https://github.com/bounswe/bounswe2023group5/wiki/Meeting-%238-Notes-27.04.2023) | Discussion | - | 2 hours|

</ul>
</details>
<details><summary>Week 10  (04.05.23 - 10.05.23)</summary>

<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Learning React | Research | [#162](https://github.com/bounswe/bounswe2023group5/issues/162) | 3 hours |
| Learning CSS And Flexbox | Research| [#163](https://github.com/bounswe/bounswe2023group5/issues/163) | 2 hours |
| Creating The JSONViewer Component | Feature | [#172](https://github.com/bounswe/bounswe2023group5/issues/172) | 5 hours |
| Change the Styles of the JsonViewer Component | Design | [#184](https://github.com/bounswe/bounswe2023group5/issues/184) | 2 hours |
</ul>

</details>
<details><summary>Week 11 (11.05.23 - 17.05.23)</summary>
<ul>

| Description | Type of Work | Issue | Time Spent |
| --- | --- | --- | --- |
| Fixing the Unique Key Warning in JsonViewer Component | Bug | [#199](https://github.com/bounswe/bounswe2023group5/issues/199) | 1 hour |
| Enhancement Request for JSONViewer Component: Updating on Form Submit and Page Change  | Enhancement | [#219](https://github.com/bounswe/bounswe2023group5/issues/219) | 1 hour |
| Implementing a Post Endpoint for Practice App| Feature | [#221](https://github.com/bounswe/bounswe2023group5/issues/221) | 4 hours |
| Implementing a Get Endpoint for Practice App| Feature| [#222](https://github.com/bounswe/bounswe2023group5/issues/222) | 2 hours |
|Creating the Schema of MongoDb GameByCategory Collection| Feature | [#228](https://github.com/bounswe/bounswe2023group5/issues/228) | 1 hour |
| Creating Achievement Rates Frontend Page | Feature | [#238](https://github.com/bounswe/bounswe2023group5/issues/238) | 1 hour |
| Creating Unit Tests for Achievement Endpoint | Feature | [#239](https://github.com/bounswe/bounswe2023group5/issues/239) | 3 hours |
| Hiding Unnecessary Fields in Frontend | Bug| [#261](https://github.com/bounswe/bounswe2023group5/issues/261) | 3 hours |
| Game Id to Game Name Convertion for Achievements Endpoint | Feature | [#280](https://github.com/bounswe/bounswe2023group5/issues/280) | 2 hours |
| Multiple Tests Trying to Connect the Same Port | Bug | [#294](https://github.com/bounswe/bounswe2023group5/issues/294) | 2 hours |
| Creating a Documentation Page for Achievements by Game Id API | Documentation | [#320](https://github.com/bounswe/bounswe2023group5/issues/320) | 2 hour |
| Creating Individual Contribution Section for Milestone Report | Documentation| [#332](https://github.com/bounswe/bounswe2023group5/issues/332) | 3 hours |
| Unit Tests Do Not Terminate | Bug | [#336](https://github.com/bounswe/bounswe2023group5/issues/336) | 1 hour |
</ul>

</details>
</blockquote>

You can access my endpoint's documentation by clicking [here](https://github.com/bounswe/bounswe2023group5/wiki/API-Documentation-for-Practice-App-Achievement-By-Game-Id)






## Third Party API's

[Steam](https://store.steampowered.com/?l=turkish) is a video game digital distribution service and storefront from Valve. Steam has a lot of free to play and paid games. They provide an api that called [Steam Web API](https://developer.valvesoftware.com/wiki/Steam_Web_API) for developers. I used this api as third party URI. Steam Web API provides a lot of functions to developers. For example, statistics of users, friends of users etc. 

<h3> Utilized endpoints </h3>

   <blockquote> 
<h3> GET: GetGlobalAchievementPercentagesForApp </h3>
     Gets achievements and success rates of the specified game.<br>
     <b>route:</b> <i>http://api.steampowered.com/ISteamUserStats/GetGlobalAchievementPercentagesForApp/v0002/?gameid={gameid}
</blockquote>

For the api doc, you can check [here](https://steamcommunity.com/dev) <br/><br/>
I used [get global achievement percentages for app](https://developer.valvesoftware.com/wiki/Steam_Web_API#GetGlobalAchievementPercentagesForApp_.28v0002.29) functionality of the steam web API. This functionality requires us a game id as a query parameter and returns a json object. This json object contains an array of json objects. Json objects in the array contain two fields named name and percent, which are name of the achievement and success rate of the achievement.

### The Information About Created Functions

<blockquote>
 <h3> GET: getAchievementsByEmail </h3>

You can access this function at /api/v1/games/achievement route. You should give a userEmail parameter. Example use is:  /api/v1/games/achievement?userEmail={userEmail}

This function retrieves the games and the achievements of the games that the user posted to the database. The request takes parameter as user email. If user email is empty, the request will send status code 400 as bad request. If there is no registered user email it returns an empty array.
</blockquote>
<blockquote>
 <h3> POST: insertAchievements </h3>

You can access this function at /api/v1/games/achievement route. You should give a valid body which contains userEmail and gameid fields to insert the least completed achievements of the game to the database.

This function posts user email, game id, game name, and the least completed three achievements of the game to the database. The request takes a json body as parameter which contains game id and user email. If the request is proper the api returns status 201 which means new entry is created. If there are no user emails it returns en error with status code 401 which means unauthorized user. If there is no game id, it returns en error with status code 400 which means bad request. The api also sends status 400 for the invalid game ids.
</blockquote>

## Unit Tests

For the unit tests JEST framework is used. By implementing various tests, covering each possible scenario, we tried to ensure that the code is functioning as expected under different conditions and inputs.

### POST /achievement

1. Checks response for correct data. It should respond with status code 201 and a success message.
```javascript
test("should respond with status code 201 and a success message in json with correct data  ", async function () {
    const response = await request(app).post(url).send(correctPostData);
    expect(response.status).toEqual(201);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("success");
    expect(response.body.message).toEqual(
      "Least completed achievements are inserted to database successfully"
    );
  },60000);
```
2. Checks response for missing email and game id. It should respond with status code 401 and a error message.
```javascript
test("should respond with status code 401 and a error message in json with missing email and game id", async function () {
    const response = await request(app).post(url).send(emptyData);

    expect(response.status).toEqual(401);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```

3. Checks response for missing email. It should respond with status code 401 and a error message.
```javascript
test("should respond with status code 201 and a success message in json with correct data  ", async function () {
  test("should respond with status code 401 and a error message in json with missing email", async function () {
    const response = await request(app).post(url).send(missingEmailData);

    expect(response.status).toEqual(401);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
  });
```

4. Checks response for missing game id. It should respond with status code 400 and a error message.
```javascript
  test("should respond with status code 400 and a error message in json with missing game id", async function () {
    const response = await request(app).post(url).send(missingGameId);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
    expect(response.body.message).toEqual(
      "You should provide all the necessary fields"
    );
  });
```

5. Checks response for wrong game id. It should respond with status code 400 and a error message.
```javascript
 test("should respond with status code 400 and a error message in json with wrong gameid", async function () {
    const response = await request(app).post(url).send(wrongGameId);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
  });
```

### GET /achievement
1. Checks response for correct data. It should respond with status code 200 and a array of json objects.
```javascript
test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(3);
    expect(response.body[0].user_email).toBeDefined();
    expect(response.body[0].game_id).toBeDefined();
    expect(response.body[0].achievement_1).toBeDefined();
    expect(response.body[0].achievement_2).toBeDefined();
    expect(response.body[0].achievement_3).toBeDefined();
    expect(response.body[0].game_name).toBeDefined();
    expect(response.body[0].user_email).toEqual("test@email.com")
  });
```
2. Checks response for correct data. It should respond with status code 200 and a array of json objects.
```javascript
 test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(3);
    expect(response.body[1].user_email).toBeDefined();
    expect(response.body[1].game_id).toBeDefined();
    expect(response.body[1].achievement_1).toBeDefined();
    expect(response.body[1].achievement_2).toBeDefined();
    expect(response.body[1].achievement_3).toBeDefined();
    expect(response.body[1].game_name).toBeDefined();
    expect(response.body[1].user_email).toEqual("test@email.com")
  });  
```
3. Checks response for correct data. It should respond with status code 200 and a array of json objects.
```javascript
  test("should respond with status code 200 and a success message in json with correct data  ", async function () {
    const response = await request(app).get(registeredUserUrl);
    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(3);
    expect(response.body[2].user_email).toBeDefined();
    expect(response.body[2].game_id).toBeDefined();
    expect(response.body[2].achievement_1).toBeDefined();
    expect(response.body[2].achievement_2).toBeDefined();
    expect(response.body[2].achievement_3).toBeDefined();
    expect(response.body[2].game_name).toBeDefined();
    expect(response.body[2].user_email).toEqual("test@email.com")
  });
```
4. Checks response for unregistered user email. It should respond with status code 200 and an empty array.
```javascript
 test("should return an empty array with a non registered user email ", async function () {
    const response = await request(app).get(nonRegisteredUserUrl);

    expect(response.status).toEqual(200);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.length).toEqual(0);
  });
```
5. Checks response for no user email. It should respond with status code 400 and a error message.
```javascript
  test("should respond with status code 400 and a a error message in json with no email", async function () {
    const response = await request(app).get(noEmail);

    expect(response.status).toEqual(400);
    expect(response.headers["content-type"]).toMatch(/json/);
    expect(response.body.status).toEqual("Error");
  });
```

## Sample Calls
### Third Party Api Sample Call (The results are shortened) (GET http://api.steampowered.com/ISteamUserStats/GetGlobalAchievementPercentagesForApp/v0002/?gameid=730)

#### Response
```json
{
    "achievementpercentages": {
        "achievements": [
            {
                "name": "GIVE_DAMAGE_LOW",
                "percent": 67.19999694824219
            },
            {
                "name": "KILL_ENEMY_RELOADING",
                "percent": 66.80000305175781
            },
            {
                "name": "UNSTOPPABLE_FORCE",
                "percent": 66.30000305175781
            },
            {
                "name": "KILL_ENEMY_LOW",
                "percent": 64.80000305175781
            },
            {
                "name": "WIN_ROUNDS_LOW",
                "percent": 64.30000305175781
            },
            {
                "name": "IMMOVABLE_OBJECT",
                "percent": 62.29999923706055
            },
            {
                "name": "EARN_MONEY_LOW",
                "percent": 61.79999923706055
            },
            {
                "name": "KILL_SNIPER_WITH_SNIPER",
                "percent": 60.79999923706055
            },
            {
                "name": "KILL_LOW_DAMAGE",
                "percent": 60.099998474121094
            },
            {
                "name": "LOSSLESS_EXTERMINATION",
                "percent": 57.20000076293945
            },
            {
                "name": "KILL_ENEMY_LAST_BULLET",
                "percent": 55.29999923706055
            },
            {
                "name": "DAMAGE_NO_KILL",
                "percent": 53.400001525878906
            },
            {
                "name": "HEADSHOTS_IN_ROUND",
                "percent": 53
            },
            {
                "name": "HIP_SHOT",
                "percent": 52.70000076293945
            },
            {
                "name": "FAST_ROUND_WIN",
                "percent": 50.599998474121094
            },
            {
                "name": "WIN_GUN_GAME_ROUNDS_ULTIMATE",
                "percent": 1.7000000476837158
            },
            {
                "name": "WIN_GUN_GAME_ROUNDS_EXTREME",
                "percent": 1.7000000476837158
            },
            {
                "name": "GUN_GAME_ROUNDS_HIGH",
                "percent": 1.7000000476837158
            }
        ]
    }
}
```

### Practice App Api Sample Post Call(POST /api/v1/games/achievement)

#### Request
```json
{
    "gameid":"730",
    "userEmail":"ali@boun.com"
}
```

#### Response
```json
{
    "status": "success",
    "message": "Least completed achievements are inserted to database successfully"
}
```


### Practice App Api Sample Get Call(GET /api/v1/games/achievement?userEmail=ali@boun.com)

#### Response
```json
[
    {
        "achievement_1": {
            "name": "ACHIEVEMENT_ALL",
            "success_rate": 5.099999904632568
        },
        "achievement_2": {
            "name": "ACHIEVEMENT_24",
            "success_rate": 6.900000095367432
        },
        "achievement_3": {
            "name": "ACHIEVEMENT_25",
            "success_rate": 6.900000095367432
        },
        "game_id": 1593500,
        "user_email": "ali@boun.com",
        "game_name": "God of War",
        "createdAt": "2023-05-12T14:07:47.127Z"
    },
    {
        "achievement_1": {
            "name": "GUN_GAME_ROUNDS_HIGH",
            "success_rate": 1.7000000476837158
        },
        "achievement_2": {
            "name": "WIN_GUN_GAME_ROUNDS_EXTREME",
            "success_rate": 1.7000000476837158
        },
        "achievement_3": {
            "name": "WIN_GUN_GAME_ROUNDS_ULTIMATE",
            "success_rate": 1.7000000476837158
        },
        "game_id": 730,
        "user_email": "ali@boun.com",
        "game_name": "Counter-Strike: Global Offensive",
        "createdAt": "2023-05-12T14:07:33.727Z"
    },
    {
        "achievement_1": {
            "name": "DOD_ALL_PACK_1",
            "success_rate": 2.4000000953674316
        },
        "achievement_2": {
            "name": "DOD_BOMBS_DEFUSED_GRIND",
            "success_rate": 2.799999952316284
        },
        "achievement_3": {
            "name": "DOD_WEAPON_MASTERY",
            "success_rate": 3
        },
        "game_id": 300,
        "user_email": "ali@boun.com",
        "game_name": "Day of Defeat: Source",
        "createdAt": "2023-05-12T14:07:27.603Z"
    },
    {
        "achievement_1": {
            "name": "PORTAL_GET_ALLBRONZE",
            "success_rate": 2.299999952316284
        },
        "achievement_2": {
            "name": "PORTAL_GET_ALLSILVER",
            "success_rate": 2.299999952316284
        },
        "achievement_3": {
            "name": "PORTAL_GET_ALLGOLD",
            "success_rate": 2.299999952316284
        },
        "game_id": 400,
        "user_email": "ali@boun.com",
        "game_name": "Portal",
        "createdAt": "2023-05-12T14:06:47.590Z"
    }
]
```

## Significant Work

In addition to writing my enpoint, functions and unit tests, I also contributed the development of the frontend with react. I and Ege developed the JsonViewer component of the frontend.

## Challenges

I have a little knowledge about react native but I never used react in my life. Learning react is the main challange for me. Using hooks is harder than it seems. When developing JsonViewer component, the recursive json objects and arrays were the main problems for us. Solving this problem is challenging for me.

Solving bugs are another chllenging issues. I resolved 2 bugs for unit tests ([#294](https://github.com/bounswe/bounswe2023group5/issues/294) and [#336](https://github.com/bounswe/bounswe2023group5/issues/336)] and frontend bugs ([#199](https://github.com/bounswe/bounswe2023group5/issues/199) and [#261](https://github.com/bounswe/bounswe2023group5/issues/261)). The hardest one is the case that multiple tests trying to connect the same port






