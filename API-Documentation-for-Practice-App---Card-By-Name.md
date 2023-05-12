## Card By Name - POST
- **Endpoint**: /api/v1/games/card
- **Definition**: Request a single card info from a third party [Hearthstone API - Single Card](https://rapidapi.com/omgvamp/api/hearthstone/) and insert relevant (desired) information to database (CardByName schema)
- **Query Parameters**: None
- **Body Data**: card_name (required): string, userEmail (required): string
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/card
```
- **Example Request Body**:
```json
{
    "card_name":"Screaming Banshee",
    "userEmail":"can@email.co"
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "Card info is inserted to database successfully"
}
```

## Card By Name - GET
- **Endpoint**: /api/v1/games/card
- **Definition**: Returns the cards that are added to the database by the user with email as *userEmail*
- **Query Parameters**: userEmail (required): string
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/card?userEmail=can@mail.co
```
- **Example Request Body**: None
- **Example Response Body**: 
```json
[
    {
        "card_id": "RLK_715",
        "card_name": "Runeforging",
        "card_set": "Core",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-12T13:40:38.323Z"
    },
    {
        "card_id": "ETC_533",
        "card_name": "Mosh Pit",
        "card_set": "Festival of Legends",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-11T20:13:25.394Z"
    },
    {
        "card_id": "RLK_Prologue_066",
        "card_name": "Hematurge",
        "card_set": "March of the Lich King",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-11T20:08:23.165Z"
    },
    {
        "card_id": "ETC_522",
        "card_name": "Screaming Banshee",
        "card_set": "Festival of Legends",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-07T16:40:46.154Z"
    },
    {
        "card_id": "RLK_225",
        "card_name": "Blightfang",
        "card_set": "March of the Lich King",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-07T16:38:30.265Z"
    },
    {
        "card_id": "RLK_083",
        "card_name": "Deathchiller",
        "card_set": "Path of Arthas",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-07T12:02:45.979Z"
    },
    {
        "card_id": "RLK_516",
        "card_name": "Bone Breaker",
        "card_set": "Path of Arthas",
        "user_email": "can@mail.co",
        "createdAt": "2023-05-07T11:57:59.138Z"
    }
]
```