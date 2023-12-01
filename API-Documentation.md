Link to the API : [Swagger](http://ec2-16-16-166-22.eu-north-1.compute.amazonaws.com/swagger-ui/index.html#/)

This documentation provides an overview of various controllers, including Tag, Review, Group, Forum, Vote, Profile, Post, Image, Game, Comment, Auth, User and Achievement. Each controller serves a specific purpose in managing different aspects and features of our application. This documentation offers insights into how to interact with these controllers effectively. Below documentation explains the functionality of each endpoint to facilitate seamless integration with our application via additionally providing *example responses* of each endpoint. (Required request body types or request parameters can be examined through Swagger documentation.)

### Tag
Tag controller consist of basic CRUD (create, read, update, delete) endpoints enable user to observe existing tags, create, update or delete one.

* Get all tags (api/tag/get-all)
Returns all tags according to the filter (based on Tag object fields) provided.
```json
[
  {
    "id": "string",
    "createdAt": "2023-12-01T10:18:31.851Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  }
]
```
* Get tag (api/tag/get)
Returns the specific tag (based on provided tagId).
```json
{
  "id": "string",
  "createdAt": "2023-12-01T10:22:51.125Z",
  "isDeleted": true,
  "name": "string",
  "tagType": "GROUP",
  "color": "string"
}
```

* Create tag (api/tag/create)
Creates a tag.
```json
{
  "id": "string",
  "createdAt": "2023-12-01T10:28:21.937Z",
  "isDeleted": true,
  "name": "string",
  "tagType": "GROUP",
  "color": "string"
}
```

* Update tag (api/tag/update)
Edits/Updates a tag.
```json
{
  "id": "string",
  "createdAt": "2023-12-01T10:29:22.513Z",
  "isDeleted": true,
  "name": "string",
  "tagType": "GROUP",
  "color": "string"
}
```

* Delete tag (api/tag/delete)
Delets a tag (softly). Returns true if deleting operations is successfull, throws an error otherwise.
```json
true
```

### Review
Review controller consist of basic CRUD (create, read, update, delete) endpoints enable user to observe existing reviews, create, update or delete one.

* Get all review (api/review/get-all)
Returns all review according to the filter (based on Review object fields) provided. Other platforms (FE/Mobile) can retrieve reviews of a game via using this enpoint.
```json
[
  {
    "id": "string",
    "reviewDescription": "string",
    "rating": 0,
    "gameId": "string",
    "reviewedUser": "string",
    "requestedUserVote": "string",
    "overallVote": 0,
    "reportNum": 0,
    "createdAt": "2023-12-01T10:36:15.476Z"
  }
]
```
* Get review (api/review/get)
Returns the specific review (based on provided reviewId).
```json
{
  "id": "string",
  "reviewDescription": "string",
  "rating": 0,
  "gameId": "string",
  "reviewedUser": "string",
  "requestedUserVote": "string",
  "overallVote": 0,
  "reportNum": 0,
  "createdAt": "2023-12-01T10:36:33.588Z"
}
```

* Create review (api/review/create)
Creates/adds a review.
```json
{
  "id": "string",
  "createdAt": "2023-12-01T10:37:30.201Z",
  "isDeleted": true,
  "reviewDescription": "string",
  "rating": 0,
  "gameId": "string",
  "reviewedBy": "string",
  "overallVote": 0,
  "voteCount": 0,
  "reportNum": 0
}
```

* Update review (api/review/update)
Edits/Updates a review. (Returns true if update is successfull, throws an error otherwise)
```json
true
```

* Delete review (api/review/delete)
Delets a review (softly). Returns true if deleting operations is successfull, throws an error otherwise.
```json
true
```

### Group
Review controller consist of basic CRUD (create, read, update, delete) endpoints enable user to observe existing reviews, create, update or delete one. Additionally, groups have different endpoints for group-specific functionalities such as (unban user, apply to group, etc.)

* Update group (api/group/update)
Updates information of a group
```json
true
```
* Unban user (api/group/unban-user)
Unbans a user which is banned from the group
```json
true
```
* Remove moderator (api/group/remove-moderator)
Remove the moderation rights of a user
```json
true
```
* Ban user (api/group/ban-user)
Bans a user from the group
```json
true
```
* Add moderator (api/group/add-moderator)
Add moderator to a group
```json
true
```
* Review application (api/group/review-application)
Enable moderator to review an application of a user (specific to private groups)
```json
true
```
* Leave group (api/group/leave)
Leave membership of a group
```json
true
```
* Join group (api/group/join)
Join a group
```json
true
```
* Create group (api/group/create)
Create a group
```json
true
```
* Apply to group (api/group/apply)
Apply to a private group (specific to private groups)
```json
true
```
* Add tag (api/group/add-tag)
Add tag to a group
```json
true
```
* List aplications (api/group/list-applications)
List application made to a group (specific to moderators)
```json
true
```
* Get group (api/group/get)
Get details of a group
```json
true
```
* Get all groups (api/group/get-all)
Get list of groups (Optional : Filtering)
```json
true
```
* Remove tag (api/group/remove-tag)
Remove tag of a group
```json
true
```
* Delete group (api/group/delete)
Delete (softly) a group
```json
true
```

### Forum
Forum controller consist of two endpoints which are basically implementation of forum specific functionalities. Since only groups and games have forums and these forums are created with the creation of groups and games concurrently, there aren't any create or get endpoints for forums since they can be accessed through games and groups referentially.

* Unban user (api/forum/unban-user)
Unbans user which is banned before from the forum
```json
true
```
* Ban user (api/forum/ban-user)
Bans user from forum
```json
true
```

### Vote
Vote controller has total of three endpoints which are get all votes, get vote and create vote.

* Create vote (api/vote/create)
Adds vote of a user to a given object (Review, Post, ...). This endpoint handles duplicate vote or other cases relevant to voting by itself
```json
true
```
* Get vote (api/vote/get)
Get detail of a vote
```json
true
```
* Get vote (api/vote/get-all)
Get list of votes
```json
true
```

### Profile
Profile controller consist of different endpoints where user can update/edit his different features of his profile such as games on his profile, his username, etc. Needless to say, read endpoints are also implemented in order to retrieve profile information of a user (or users).

* Remove game (api/profile/remove-game)
Remove game from a profile
```json
true
```
* Edit/update profile (api/profile/edit)
Edit profile information
```json
true
```
* Add game (api/profile/add-game)
Add game to a profile
```json
true
```
* Get profile (api/profile/get)
Get profile information detail
```json
true
```
* Get activities (api/profile/get-activities)
Get latest activities of a profile
```json
true
```

### Post
Post controller consist of basic CRUD endpoints as well as post-specific endpoints (e.g. get post comments).

* Edit/update post (api/post/edit)
Edit information of a post
```json
true
```
* Add/create post (api/post/create)
Create a post
```json
true
```
* Get list of posts (api/post/get-post-list)
Retrieve list of posts
```json
true
```
* Get post detail (api/post/get-post-detail)
Retrieve detail of a post
```json
true
```
* Get comments of a post (api/post/get-post-detail)
Retrieve list of comments under a post
```json
true
```
* Delete a post (api/post/delete)
Delete (softly) a post
```json
true
```

### Game
Game controller consist of basic CRUD endpoints as well as game-specific tag operations (e.g. add tag to a game).

* Get list of games (api/game/get-game-list)
Retrieve list of games (Optional : Filtering)
```json
true
```
* Add/create game (api/game/create)
Create a game with the provided game information
```json
true
```
* Add tag to a game (api/game/add-tag)
Add tag to the provided game
```json
true
```
* Get game detail (api/game/ get-game)
Retrieve details of a game
```json
true
```
* Get tags of a game (api/game/get-all-tags)
Retrieve tags of a game
```json
true
```
* Get game by name (api/game/get-by-name)
Retrieve game detail by providing game name (instead of gameId)
```json
true
```
* Remove a tag from game (api/game/remove-tag)
Remove a tag from the specified game
```json
true
```

### Comment
Comment controller consist of basic CRUD endpoints as well as comment-specific endpoints (e.g. reply to a comment).

* Reply to a comment (api/comment/reply)
Add a reply to a comment
```json
true
```
* Edit a comment (api/comment/edit)
```json
true
```
* Create/add a comment (api/comment/create)
```json
true
```
* Delete a comment (api/comment/delete)
Delete (softly) a comment
```json
true
```

### Authorization (Auth)
Auth controller consist of authorization related endpoints such as register, login, forgot password, etc.

* Verification of reset code (api/auth/verify-reset-code)
Verify the reset code provided by the user
```json
true
```
* Register user (api/auth/register)
Endpoint that handles register operation
```json
true
```
* Me endpoint (user authentication) (api/auth/me)
Returns user information based on the retrieved token
```json
true
```
* Login user (api/auth/login)
Endpoint that handles login operation
```json
true
```
* Forgot password (api/auth/forgot-password)
Endpoint that handles forgot password operation (including sending mail, etc.)
```json
true
```
* Change password (api/auth/change-password)
Endpoint that handles change password operation (including old password matching)
```json
true
```

### Achievement
Achievement controller consist of achievement related CRUD endpoints as well as achievement-specific endpoints (e.g. grant achievement to a user)

* Update achievement (api/achievemet/update)
Edit information of an achievement
```json
true
```
* Grant achievement to a user (api/achievement/grant-achievement)
Give permission to a user to grant the provided achievement (specific to admins)
```json
true
```
* Create an achievement (api/achievement/create)
```json
true
```
* Get game (type) achievements (api/achievement/get-game-achievements)
Get achievements of type "Game"
```json
true
```
* Delete achievement (api/achievement/delete)
Delete (softly) an achievement
```json
true
```
* Delete achievement by name (api/achievement/delete-by-name)
Delete (softly) an achievement with provided name (instead of achievementId)
```json
true
```

### Image
Image controller consists of single endpoint which is simply uploads the provided image to our server and returns the path of the image for further access

* Update image (api/image/upload)
```json
true
```

### User
User controller consist of endpoints which are used inside other endpoints through API calls in backend. In other words, these endpoints are used by backend developers, basic users of our web application don't directly access these endpoints. (Note : Reader can think "Profile" entity to be an abstraction of our "User" entity. Profile enpoints are open to outside users whereas user endpoints are not.)

* Change role of a user (api/user/change-role)
```json
true
```
* Get list of users (api/user/get-all)
```json
true
```
* Delete a user (api/user/delete)
```json
true
```

