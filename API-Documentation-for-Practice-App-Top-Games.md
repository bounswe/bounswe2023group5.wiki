## Top Games - POST
- **Endpoint**: /api/v1/games/topgames
- **Definition**: Requests the data for the top 100 games from a third party API and inserts them into the database
- **Query Parameters**: None
- **Body Data**: userEmail:string (it is required), number:integer (it is required)
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/topgames
```
- **Example Request Body**:
```json
{
    "userEmail":"john@mail.com",
    "number":2
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "Info for top games is inserted into DB successfully"
}
```

## Top Games - GET
- **Endpoint**: /api/v1/games/topgames
- **Definition**: Returns the top n games that are added to the database for the user with email as *userEmail*. n is the number of games added to the database by this user in the last post request.
- **Query Parameters**: userEmail: string (it is required)
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/topgames?userEmail=john@mail.com
```
- **Example Request Body**: None
- **Example Response Body**: (There may be up to 100 json objects in the response only two of them is shown in the example)
```json
[
    {
        "user_email": "john@mail.com",
        "name": "Dota 2",
        "developer": "Valve",
        "publisher": "Valve",
        "owners": "200,000,000 .. 500,000,000",
        "average_forever": "37272",
        "average_2weeks": "1526",
        "median_forever": "869",
        "median_2weeks": "724",
        "price": "0",
        "initialprice": "0",
        "discount": "0",
        "ccu": "538803",
        "createdAt": "2023-05-11T14:18:31.571Z"
    },
    {
        "user_email": "john@mail.com",
        "name": "Counter-Strike: Global Offensive",
        "developer": "Valve, Hidden Path Entertainment",
        "publisher": "Valve",
        "owners": "50,000,000 .. 100,000,000",
        "average_forever": "28762",
        "average_2weeks": "794",
        "median_forever": "5491",
        "median_2weeks": "351",
        "price": "0",
        "initialprice": "0",
        "discount": "0",
        "ccu": "1394846",
        "createdAt": "2023-05-11T14:18:31.571Z"
    }
]
```