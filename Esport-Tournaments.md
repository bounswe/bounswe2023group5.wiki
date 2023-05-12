## Esport Tournaments - POST
- **Endpoint**: /api/v1/games/tournaments
- **Definition**: Requests the data for the esport tournaments from a third party API and inserts them into the database.
- **Query Parameters**: None
- **Body Data**: userEmail:string (required)
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/tournaments
```
- **Example Request Body**:
```json
{
    "userEmail":"john@mail.com"
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "tournaments for esports are inserted to database successfully"
}
```

## Esport Tournaments - GET
- **Endpoint**: /api/v1/games/tournaments
- **Definition**: Returns the esport tournaments that are added to the database for the user with email as *userEmail*
- **Query Parameters**: userEmail: string (required)
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/tournaments?userEmail=john@mail.com
```
- **Example Request Body**: None
- **Example Response Body**:
```json
[
    {
        "user_email": "john@mail.com",
        "id": 1570,
        "name": "Dota 2",
        "flag": "dota-2",
        "createdAt": "2023-05-12T13:21:58.550Z"
    },
    {
        "user_email": "john@mail.com",
        "id": 1572,
        "name": "CS:GO",
        "flag": "csgo",
        "createdAt": "2023-05-12T13:21:58.550Z"
    },
]
```