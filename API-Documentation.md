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
```json
true
```
* Unban user (api/group/unban-user)
```json
true
```
* Remove moderator (api/group/remove-moderator)
```json
true
```
* Ban user (api/group/ban-user)
```json
true
```
* Add moderator (api/group/add-moderator)
```json
true
```
* Review application (api/group/review-application)
```json
true
```
* Leave group (api/group/leave)
```json
true
```
* Join group (api/group/join)
```json
true
```
* Create group (api/group/create)
```json
true
```
* Apply to group (api/group/apply)
```json
true
```
* Add tag (api/group/add-tag)
* List aplications (api/group/list-applications)
* Get group (api/group/get)
* Get all groups (api/group/get-all)
* Remove tag (api/group/remove-tag)
* Delete group (api/group/delete)
