## Games By Genre - POST
- **Endpoint**: */api/v1/games/choice*
- **Definition**: *Requests the data for a Rock Paper Scissors game choice from a third party API and inserts them into the database*
- **Query Parameters**: None
- **Body Data**: *userEmail:string* (*it is required*) , *choice:string* (*it is required*)
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/choice
```
- **Example Request Body**:
```json
{
    "choice":"paper"
    "userEmail":"john@mail.com"
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "Game info is inserted to database successfully"
}
```

## Games By Genre - GET
- **Endpoint**: */api/v1/games/choice*
- **Definition**: *Returns information about the Rock Paper Scissors games that are added to the database for the user with email as userEmail*
- **Query Parameters**: *userEmail: string (it is required)*
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/choice?userEmail=john@mail.com
```
- **Example Request Body**: None
- **Example Response Body**:
```json
[
    {
    "user_email": "a@a"
    "user_choice": "scissors"
    "user_beats": "paper"
    "ai_choice": "paper"
    "ai_beats": "rock"
    "result": "You win"
    }
]
```