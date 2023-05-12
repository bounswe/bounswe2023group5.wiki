## Game Reviews - POST

<blockquote><b>!!!VERY IMPORTANT NOTE!!! <br> 
You can only issue 25 requests per day to this endpoint due to the external api restrictions. 
</blockquote>

- **Endpoint**: /api/v1/games/reviews
- **Definition**: Requests game review data from an external api
- **Query Parameters**: None
- **Body Data**: 
  - userEmail:string (required)
  - gameNameCriteria: string (required)
  - sort: string (optional)
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/review
```
- **Example Request Bodies**:
```json
{
    "userEmail":"john@mail.com",
    "gameNameCriteria": "human fall flat"
}
```
```json
{
    "userEmail":"john@mail.com",
    "gameNameCriteria": "human fall flat"
    "sort": "score-high"
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "Game reviews for the game Human: Fall Flat are inserted to the database successfully"
}
```
- **!!! Erroneous Request Bodies**:
```json
{
    "gameNameCriteria": "human fall flat"
}
```
```json
{
    "userEmail":"john@mail.com"
}
```
- **!!! Error Response**:
```json
{
    "id": 4,
    "status": "Error",
    "message": "You should provide all the necessary fields"
}
```

## Game Reviews - GET
- **Endpoint**: /api/v1/games/review
- **Definition**: Returns the game reviews that are added to the database for the user with email *userEmail*
- **Query Parameters**: userEmail: string (required)
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/review?userEmail=john@mail.com
```
- **Example Request Body**: None
- **Example Response Body**: (All game review requests that user have issued so far is returned)
```json
[
    {
        "user_email": "john@mail.com",
        "game_name": "Human: Fall Flat",
        "game_id": 2906,
        "reviews": [
            {
                "review_text": "Human: Fall Flat’s slapstick controls and ridiculous animation do a great job of making repeated, frustrating, and unfair failure at physics puzzles seem fun for a while. And when that fun runs out, you can extend it by bringing in a friend and drawing silly things on your goofball character. If you don’t play it, watch someone play it.",
                "publish_date": "2016-07-28T04:00:00.000Z"
            },
            {
                "review_text": "An abrupt ending that doesn't have much of a climax and some moments of fist-clenching frustration keep Human: Fall Flat from the upper echelons of puzzle gaming, but it's still something I plan on going back to with friends. Plus, it lets you draw on your character, leading to the butt you see in all of the screenshots. Apparently, I wasn't the only one who thought this was hilarious. This one was for you, Laura!",
                "publish_date": "2016-08-06T04:00:00.000Z",
            },
            {
                "review_text": "Human Fall Flat is a game that’s aware of how unusual it is and builds to its own strengths. Bob’s ungainly controls work particularly well in the invitingly designed worlds that let you play around, cheat and conspire with a co-op buddy.",
                "publish_date": "2016-07-27T04:00:00.000Z",
            }
       ],
       "createdAt": {
          "$date": "2023-05-07T22:14:54.465Z"
       }
    },
    {
        "user_email": "john@mail.com",
        "game_name": "Human: Fall Flat",
        "game_id": 2906,
        "reviews": [
            {
                "review_text": "All told, this is yet another excellent port of Minecraft, nothing more and nothing less. With that being said, we would strongly recommend that you pick up this version, as the versatile setup of the Switch allows this to be the most easily accessible and playable Minecraft to date. That convenience factor is the only real notable difference, however, so it’s up to you whether that justifies paying for another version of Minecraft. If you want to play the best portable version of the game, however, look no further",
                "publish_date": "2017-05-11T00:00:00.000Z"
            },
            {
                "review_text": "It looks good, plays well and hits all the classic Minecraft buttons, but with the bonus that your Minecraft addiction is a little easier to fit in with normal life. Throw in some of the best themed Minecraft content around and you have a must-have for Switch gamers, albeit not the absolutely best version of the game.",
                "publish_date": "2017-05-15T00:00:00.000Z",
            },
            {
                "review_text": "A revolutionary game developed on a brilliant idea, Minecraft is a sandbox made on exploration and construction, a fresh and rewarding experience for every kind of gamer.",
                "publish_date": "2011-11-25T00:00:00.000Z",
            }
       ],
       "createdAt": {
          "$date": "2023-05-06T22:14:54.465Z"
       }
    }
]
```

- **!!! Erroneous Request Query**: 
```
http://localhost:3001/api/v1/games/review?userEmail=notfoundindatabase@email.com
```

- **!!! Error Response:**
```json
{
    "id": 1,
    "status": "Error",
    "message": "There is no game that you've searched for its reviews before"
}
```