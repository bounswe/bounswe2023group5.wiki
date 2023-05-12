## *Functionality* - POST
- **Endpoint**: /api/v1/games/user
- **Definition**: Requests the games that user with steamid own from the third party api and adds it to the database after filtering them by their minimum playtime on Windows platform.
- **Query Parameters**: None
- **Body Data**: userEmail:Text (Required), steamid:Number (Required), minPlaytime:Number (Not Required)
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/user
```
- **Example Request Body**: (*some description if the whole body cannot be shown*
)
```json
{
    "steamid": "76561198310035929",
    "userEmail": "deniz@example.com",
    "minPlaytime": "30"
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "Games are inserted to database successfully"
}
```

## *Functionality* - GET
- **Endpoint**: api/v1/games/user
- **Definition**: Will get the query results that are requested from the given email.
- **Query Parameters**: userEmail:Text (Required)
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/user?userEmail=deniz@example.com
```
- **Example Response Body**:
```json
{
    "user_email": "deniz@example.com",
    "games": [
        {
            "game_id": 105600,
            "playtime": 151,
            "playtime_on_windows": 37,
            "_id": "645d6563dfe43c5276acf07b"
        },
        {
            "game_id": 238960,
            "playtime": 2036,
            "playtime_on_windows": 177,
            "_id": "645d6563dfe43c5276acf07c"
        },
        {
            "game_id": 730,
            "playtime": 1595,
            "playtime_on_windows": 654,
            "_id": "645d6563dfe43c5276acf07d"
        },
        {
            "game_id": 578080,
            "playtime": 125,
            "playtime_on_windows": 125,
            "_id": "645d6563dfe43c5276acf07e"
        }
    ],
    "createdAt": "2023-05-11T22:00:03.969Z"
}
```