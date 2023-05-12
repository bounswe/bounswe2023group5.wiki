## Game Suggestions - POST
- **Endpoint**: /api/v1/games/suggestion
- **Definition**: Fetchs five different game suggestions using ChatGPT based on the input prompt and inserts into the database
- **Query Parameters**: None
- **Body Data**:
  - userEmail:string (required)
  - enjoyedGames: string (required)
  - preferredGameType: string (required)
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/suggestion
```
- **Example Request Body**:
```json
{
    "userEmail":"test@test.com",
    "preferredGameType": "Action",
    "enjoyedGames": "Counter Strike 1.6 and Metin 2"
}
```
- **Example Response Body**:
```json
{
    "status": "success",
    "message": "Game suggestion is inserted to database successfully"
}
```

## Game Suggestions - GET
- **Endpoint**: api/v1/games/suggestion
- **Definition**: Returns the game suggestions that are added to the database for the user with email userEmail
- **Query Parameters**: userEmail: string (required)
- **Body Data**: None
- **Example Request Query**: 
```
http://localhost:3001/api/v1/games/suggestion?userEmail=test@test.com
```
- **Example Request Body**: None
- **Example Response Body**: (Game suggestions that have been generated for that user email)
```json
[
  {
    "_id": "645e3d9ed714970cbba7d2b9",
    "enjoyed_games": "Fall guys",
    "preferred_game_type": "Platformer",
    "ai_suggestion": "Based on your preference for platformer games and enjoyment of Fall Guys, here are five game recommendations:\n\n1. Super Mario Odyssey - a popular and fun platformer game on the Nintendo Switch.\n2. Ori and the Will of the Wisps - a visually stunning and challenging platformer game available on multiple platforms.\n3. Celeste - a critically acclaimed and highly awarded platformer game with a touching story and beautiful design.\n4. Hollow Knight - a challenging and atmospheric platformer game with a deep and immersive world to explore.\n5. Rayman Legends - a colorful and engaging platformer game with a great emphasis on co-op and multiplayer gameplay.",
    "createdAt": "2023-05-12T13:22:38.603Z"
  },
  {
    "_id": "645e3ce9d714970cbba7d2b4",
    "enjoyed_games": "Counter Strike 1.6 and Metin 2",
    "preferred_game_type": "Action-Adventure",
    "ai_suggestion": "Based on the information provided, some game recommendations for Action-Adventure games could be:\n\n1. Assassin's Creed series\n2. Tomb Raider series\n3. Uncharted series\n4. Batman: Arkham series\n5. Prince of Persia series",
    "createdAt": "2023-05-12T13:19:37.297Z"
  }
]
```