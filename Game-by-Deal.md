## *Functionality* - POST
- **Endpoint**: */api/v1/games/deal*
- **Definition**: *This endpoint is designed to enable the retrieval of games available on the Steam Store based on user-defined parameters, with results sorted by price. Additionally, the request and corresponding response are saved to a database for future reference. This functionality promotes data accessibility and enhances record-keeping processes.*
- **Body Data**: 
    - userEmail: String *Required"
    - upperPrice: Number
    - title: String
    - dealCount: Number
    - minimumRating: Number
    - onSale: Boolean *Default False*
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/deal
```
- **Example Request Body**:
```json
{
    "userEmail": "test@email.com",
    "upperPrice": 10,
    "title": "Warrior",
    "dealCount": 1,
    "minimumRating": 50,
    "onSale": true
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "History is inserted to database successfully"
}
```

## *Functionality* - GET
- **Endpoint**: *api/v1/games/deal*
- **Definition**: *This GET endpoint efficiently retrieves a user's request history from the database, presenting the most recent requests first. By drawing on stored data, this feature supports seamless record-keeping and enhances user browsing capabilities.*
- **Query Parameters**:
    - userEmail: String *Required*
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/deal?userEmail=jane@doe.com
```
- **Example Request Body**: 
```json
{
}
```
- **Example Response Body**:
```json
{
    "user_email": "test@test.com",
    "title": "al",
    "upper_price": 5,
    "deals": [
      {
        "title": "Making History: The Calm and the Storm",
        "sale_price": "0.49",
        "normal_price": "4.99",
        "steam_rating_text": "Mostly Positive",
        "rating": "50%",
        "is_on_sale": true,

      }
    ]
}
```