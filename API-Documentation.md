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
Delets a tag (softly). Returns true if deleting operations is successful, throws an error otherwise.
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
Edits/Updates a review. (Returns true if update is successful, throws an error otherwise)
```json
true
```

* Delete review (api/review/delete)
Delets a review (softly). Returns true if deleting operations is successful, throws an error otherwise.
```json
true
```

### Group
Review controller consist of basic CRUD (create, read, update, delete) endpoints enable user to observe existing reviews, create, update or delete one. Additionally, groups have different endpoints for group-specific functionalities such as (unban user, apply to group, etc.)

* Update group (api/group/update)
Updates information of a group
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:07:10.381Z",
  "isDeleted": true,
  "title": "string",
  "description": "string",
  "membershipPolicy": "PUBLIC",
  "tags": [
    "string"
  ],
  "gameId": "string",
  "forumId": "string",
  "quota": 0,
  "moderators": [
    "string"
  ],
  "members": [
    "string"
  ],
  "bannedMembers": [
    "string"
  ],
  "avatarOnly": true
}
```
* Unban user (api/group/unban-user)
Unbans a user which is banned from the group, returns true if operation is succesful, throws error otherwise.
```json
true
```
* Remove moderator (api/group/remove-moderator)
Remove the moderation rights of a user, returns true if operation is succesful, throws error otherwise.
```json
true
```
* Ban user (api/group/ban-user)
Bans a user from the group, returns true if operation is succesful, throws error otherwise.
```json
true
```
* Add moderator (api/group/add-moderator)
Add moderator to a group, returns true if operation is succesful, throws error otherwise.
```json
true
```
* Review application (api/group/review-application)
Enable moderator to review an application of a user (specific to private groups). If application is accepted, return true. Returns false if application is rejected
```json
true
```
* Leave group (api/group/leave)
Leave membership of a group, returns true if succesful, throws an error otherwise.
```json
true
```
* Join group (api/group/join)
Join a group. Returns true if joining is succesful, throws error otherwise.
```json
true
```
* Create group (api/group/create)
Create a group
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:08:15.849Z",
  "isDeleted": true,
  "title": "string",
  "description": "string",
  "membershipPolicy": "PUBLIC",
  "tags": [
    "string"
  ],
  "gameId": "string",
  "forumId": "string",
  "quota": 0,
  "moderators": [
    "string"
  ],
  "members": [
    "string"
  ],
  "bannedMembers": [
    "string"
  ],
  "avatarOnly": true
}
```
* Apply to group (api/group/apply)
Apply to a private group (specific to private groups). Returns true if application is successful, throws error otherwise.
```json
true
```
* Add tag (api/group/add-tag)
Add tag to a group
```json
{
  "groupId": "string",
  "addedTag": {
    "id": "string",
    "createdAt": "2023-12-01T12:08:15.853Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  }
}
```
* List aplications (api/group/list-applications)
List application made to a group (specific to moderators)
```json
[
  {
    "id": "string",
    "appliedAt": "2023-12-01T12:08:15.854Z",
    "applicant": {
      "id": "string",
      "createdAt": "2023-12-01T12:08:15.854Z",
      "isDeleted": true,
      "username": "string",
      "password": "string",
      "email": "string",
      "role": "BASIC",
      "isVerified": true,
      "verified": true
    },
    "group": {
      "id": "string",
      "createdAt": "2023-12-01T12:08:15.854Z",
      "isDeleted": true,
      "title": "string",
      "description": "string",
      "membershipPolicy": "PUBLIC",
      "tags": [
        "string"
      ],
      "gameId": "string",
      "forumId": "string",
      "quota": 0,
      "moderators": [
        "string"
      ],
      "members": [
        "string"
      ],
      "bannedMembers": [
        "string"
      ],
      "avatarOnly": true
    },
    "message": "string",
    "status": "PENDING"
  }
]
```
* Get group (api/group/get)
Get details of a group
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "membershipPolicy": "PUBLIC",
  "tags": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:08:15.856Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "gameId": "string",
  "forumId": "string",
  "quota": 0,
  "moderators": [
    {
      "id": "string",
      "username": "string",
      "photoUrl": "string"
    }
  ],
  "members": [
    {
      "id": "string",
      "username": "string",
      "photoUrl": "string"
    }
  ],
  "bannedMembers": [
    {
      "id": "string",
      "username": "string",
      "photoUrl": "string"
    }
  ],
  "avatarOnly": true,
  "createdAt": "2023-12-01T12:08:15.856Z",
  "userJoined": true
}
```
* Get all groups (api/group/get-all)
Get list of groups (Optional : Filtering)
```json
[
  {
    "id": "string",
    "title": "string",
    "description": "string",
    "membershipPolicy": "PUBLIC",
    "tags": [
      {
        "id": "string",
        "createdAt": "2023-12-01T12:08:15.859Z",
        "isDeleted": true,
        "name": "string",
        "tagType": "GROUP",
        "color": "string"
      }
    ],
    "gameId": "string",
    "forumId": "string",
    "quota": 0,
    "moderators": [
      "string"
    ],
    "members": [
      "string"
    ],
    "bannedMembers": [
      "string"
    ],
    "avatarOnly": true,
    "createdAt": "2023-12-01T12:08:15.859Z",
    "userJoined": true
  }
]
```
* Remove tag (api/group/remove-tag)
Remove tag of a group. Returns true if removing is successful, throws error otherwise.
```json
true
```
* Delete group (api/group/delete)
Delete (softly) a group. Returns true if deletion is successful, throws error otherwise.
```json
true
```

### Forum
Forum controller consist of two endpoints which are basically implementation of forum specific functionalities. Since only groups and games have forums and these forums are created with the creation of groups and games concurrently, there aren't any create or get endpoints for forums since they can be accessed through games and groups referentially.

* Unban user (api/forum/unban-user)
Unbans user which is banned before from the forum. Returns true if unbanning is successful, throws error otherwise.
```json
true
```
* Ban user (api/forum/ban-user)
Bans user from forum. Returns true if banning is successful, throws error otherwise.
```json
true
```

### Vote
Vote controller has total of three endpoints which are get all votes, get vote and create vote.

* Create vote (api/vote/create)
Adds vote of a user to a given object (Review, Post, ...). This endpoint handles duplicate vote or other cases relevant to voting by itself
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:10:48.684Z",
  "isDeleted": true,
  "voteType": "GAME",
  "typeId": "string",
  "choice": "UPVOTE",
  "votedBy": "string"
}
```
* Get vote (api/vote/get)
Get detail of a vote
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:10:59.740Z",
  "isDeleted": true,
  "voteType": "GAME",
  "typeId": "string",
  "choice": "UPVOTE",
  "votedBy": "string"
}
```
* Get vote (api/vote/get-all)
Get list of votes
```json
[
  {
    "id": "string",
    "createdAt": "2023-12-01T12:11:10.443Z",
    "isDeleted": true,
    "voteType": "GAME",
    "typeId": "string",
    "choice": "UPVOTE",
    "votedBy": "string"
  }
]
```

### Profile
Profile controller consist of different endpoints where user can update/edit his different features of his profile such as games on his profile, his username, etc. Needless to say, read endpoints are also implemented in order to retrieve profile information of a user (or users).

* Remove game (api/profile/remove-game) (POST)
This endpoint allows users to remove games from their profile. It offers flexibility and control to the users over their profile content, ensuring that their interests are accurately represented. Removing a game might be relevant for users who no longer play or associate with that game, helping them keep their profile aligned with their current gaming interests.
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:11:29.679Z",
  "isDeleted": true,
  "userId": "string",
  "achievements": [
    "string"
  ],
  "reviewCount": 0,
  "voteCount": 0,
  "commentCount": 0,
  "postCount": 0,
  "isReviewedYet": true,
  "isVotedYet": true,
  "isCommentedYet": true,
  "isPostedYet": true,
  "isPrivate": true,
  "profilePhoto": "string",
  "games": [
    "string"
  ],
  "steamProfile": "string",
  "epicGamesProfile": "string",
  "xboxProfile": "string"
}
```
* Edit/update profile (api/profile/edit) (POST)
Registered users can update their profile information using this endpoint. This feature enables users to maintain up-to-date information, such as their name, profile picture, game store profile links and additional preferences. The changes are immediately reflected on the user's profile, ensuring that their public persona on the platform is current and reflects their desired image.
```json
{
  "username": "string",
  "isPrivate": true,
  "profilePhoto": "string",
  "steamProfile": "string",
  "epicGamesProfile": "string",
  "xboxProfile": "string"
}
```
* Add game (api/profile/add-game) (POST)
Users can add games to their profile with this endpoint, showcasing their gaming interests and experiences. This function enhances the social aspect of the platform, allowing users to share their gaming preferences and find like-minded individuals or groups. It also assists in personalizing the user experience, as the platform can suggest content based on the games in a user's profile.
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:11:54.416Z",
  "isDeleted": true,
  "userId": "string",
  "achievements": [
    "string"
  ],
  "reviewCount": 0,
  "voteCount": 0,
  "commentCount": 0,
  "postCount": 0,
  "isReviewedYet": true,
  "isVotedYet": true,
  "isCommentedYet": true,
  "isPostedYet": true,
  "isPrivate": true,
  "profilePhoto": "string",
  "games": [
    "string"
  ],
  "steamProfile": "string",
  "epicGamesProfile": "string",
  "xboxProfile": "string"
}
```
* Get profile (api/profile/get) (GET)
This endpoint allows any user, including guests, to view a user's profile if it is set to public. The user's ID is required as a parameter. Only the owner of the profile and admins will have access to a private profile.
```json
{
  "id": "string",
  "user": {
    "id": "string",
    "createdAt": "2023-12-01T12:12:17.875Z",
    "isDeleted": true,
    "username": "string",
    "password": "string",
    "email": "string",
    "role": "BASIC",
    "isVerified": true,
    "verified": true
  },
  "achievements": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:12:17.875Z",
      "isDeleted": true,
      "title": "string",
      "description": "string",
      "icon": "string",
      "type": "GAME",
      "game": "string"
    }
  ],
  "reviewCount": 0,
  "voteCount": 0,
  "commentCount": 0,
  "postCount": 0,
  "isReviewedYet": true,
  "isVotedYet": true,
  "isCommentedYet": true,
  "isPostedYet": true,
  "isPrivate": true,
  "profilePhoto": "string",
  "games": [
    {
      "id": "string",
      "gameName": "string",
      "gameDescription": "string",
      "gameIcon": "string",
      "overallRating": 0,
      "ratingCount": 0,
      "releaseDate": "2023-12-01T12:12:17.875Z",
      "forum": "string",
      "playerTypes": [
        {
          "id": "string",
          "createdAt": "2023-12-01T12:12:17.875Z",
          "isDeleted": true,
          "name": "string",
          "tagType": "GROUP",
          "color": "string"
        }
      ],
      "genre": [
        {
          "id": "string",
          "createdAt": "2023-12-01T12:12:17.875Z",
          "isDeleted": true,
          "name": "string",
          "tagType": "GROUP",
          "color": "string"
        }
      ],
      "production": {
        "id": "string",
        "createdAt": "2023-12-01T12:12:17.875Z",
        "isDeleted": true,
        "name": "string",
        "tagType": "GROUP",
        "color": "string"
      },
      "duration": {
        "id": "string",
        "createdAt": "2023-12-01T12:12:17.875Z",
        "isDeleted": true,
        "name": "string",
        "tagType": "GROUP",
        "color": "string"
      },
      "platforms": [
        {
          "id": "string",
          "createdAt": "2023-12-01T12:12:17.875Z",
          "isDeleted": true,
          "name": "string",
          "tagType": "GROUP",
          "color": "string"
        }
      ],
      "artStyles": [
        {
          "id": "string",
          "createdAt": "2023-12-01T12:12:17.875Z",
          "isDeleted": true,
          "name": "string",
          "tagType": "GROUP",
          "color": "string"
        }
      ],
      "developer": {
        "id": "string",
        "createdAt": "2023-12-01T12:12:17.875Z",
        "isDeleted": true,
        "name": "string",
        "tagType": "GROUP",
        "color": "string"
      },
      "otherTags": [
        {
          "id": "string",
          "createdAt": "2023-12-01T12:12:17.875Z",
          "isDeleted": true,
          "name": "string",
          "tagType": "GROUP",
          "color": "string"
        }
      ],
      "minSystemReq": "string",
      "createdAt": "2023-12-01T12:12:17.875Z",
      "isDeleted": true
    }
  ],
  "reviews": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:12:17.875Z",
      "isDeleted": true,
      "reviewDescription": "string",
      "rating": 0,
      "gameId": "string",
      "reviewedBy": "string",
      "overallVote": 0,
      "voteCount": 0,
      "reportNum": 0
    }
  ],
  "groups": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:12:17.875Z",
      "isDeleted": true,
      "title": "string",
      "description": "string",
      "membershipPolicy": "PUBLIC",
      "tags": [
        "string"
      ],
      "gameId": "string",
      "forumId": "string",
      "quota": 0,
      "moderators": [
        "string"
      ],
      "members": [
        "string"
      ],
      "bannedMembers": [
        "string"
      ],
      "avatarOnly": true
    }
  ],
  "steamProfile": "string",
  "epicGamesProfile": "string",
  "xboxProfile": "string"
}
```
* Get activities (api/profile/get-activities) (GET)
Registered users can view their recent activities on the platform using this endpoint. After logging in, a user can access their activity history, such as game reviews, votes or comments they have made. This feature provides a personalized experience, allowing users to easily track and revisit their contributions on the platform.
```json
[
  {
    "typeId": "string",
    "type": "REVIEW",
    "parentId": "string",
    "parentType": "string",
    "description": "string",
    "createdAt": "2023-12-01T12:12:32.147Z"
  }
]
```

### Post
Post controller consist of basic CRUD endpoints as well as post-specific endpoints (e.g. get post comments).

* Edit/update post (api/post/edit)
Edit information of a post
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:12:49.324Z",
  "isDeleted": true,
  "title": "string",
  "postContent": "string",
  "postImage": "string",
  "poster": "string",
  "forum": "string",
  "lastEditedAt": "2023-12-01T12:12:49.324Z",
  "tags": [
    "string"
  ],
  "inappropriate": true,
  "locked": true,
  "overallVote": 0,
  "voteCount": 0,
  "achievement": "string"
}
```
* Add/create post (api/post/create)
Create a post
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:13:01.813Z",
  "isDeleted": true,
  "title": "string",
  "postContent": "string",
  "postImage": "string",
  "poster": "string",
  "forum": "string",
  "lastEditedAt": "2023-12-01T12:13:01.813Z",
  "tags": [
    "string"
  ],
  "inappropriate": true,
  "locked": true,
  "overallVote": 0,
  "voteCount": 0,
  "achievement": "string"
}
```
* Get list of posts (api/post/get-post-list)
Retrieve list of posts
```json
[
  {
    "id": "string",
    "title": "string",
    "postContent": "string",
    "poster": {
      "id": "string",
      "createdAt": "2023-12-01T12:13:29.213Z",
      "isDeleted": true,
      "username": "string",
      "password": "string",
      "email": "string",
      "role": "BASIC",
      "isVerified": true,
      "verified": true
    },
    "userVote": "UPVOTE",
    "postImage": "string",
    "achievement": {
      "id": "string",
      "createdAt": "2023-12-01T12:13:29.213Z",
      "isDeleted": true,
      "title": "string",
      "description": "string",
      "icon": "string",
      "type": "GAME",
      "game": "string"
    },
    "lastEditedAt": "2023-12-01T12:13:29.213Z",
    "createdAt": "2023-12-01T12:13:29.213Z",
    "isEdited": true,
    "tags": [
      {
        "id": "string",
        "createdAt": "2023-12-01T12:13:29.213Z",
        "isDeleted": true,
        "name": "string",
        "tagType": "GROUP",
        "color": "string"
      }
    ],
    "inappropriate": true,
    "overallVote": 0,
    "voteCount": 0,
    "commentCount": 0
  }
]
```
* Get post detail (api/post/get-post-detail)
Retrieve detail of a post
```json
{
  "title": "string",
  "postContent": "string",
  "postImage": "string",
  "poster": {
    "id": "string",
    "createdAt": "2023-12-01T12:13:44.950Z",
    "isDeleted": true,
    "username": "string",
    "password": "string",
    "email": "string",
    "role": "BASIC",
    "isVerified": true,
    "verified": true
  },
  "userVote": "UPVOTE",
  "forum": "string",
  "achievement": {
    "id": "string",
    "createdAt": "2023-12-01T12:13:44.950Z",
    "isDeleted": true,
    "title": "string",
    "description": "string",
    "icon": "string",
    "type": "GAME",
    "game": "string"
  },
  "lastEditedAt": "2023-12-01T12:13:44.950Z",
  "tags": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:13:44.950Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "inappropriate": true,
  "locked": true,
  "overallVote": 0,
  "voteCount": 0
}
```
* Get comments of a post (api/post/get-post-detail)
Retrieve list of comments under a post
```json
[
  {
    "id": "string",
    "commentContent": "string",
    "commenter": {
      "id": "string",
      "createdAt": "2023-12-01T12:14:01.360Z",
      "isDeleted": true,
      "username": "string",
      "password": "string",
      "email": "string",
      "role": "BASIC",
      "isVerified": true,
      "verified": true
    },
    "post": "string",
    "lastEditedAt": "2023-12-01T12:14:01.360Z",
    "createdAt": "2023-12-01T12:14:01.360Z",
    "isEdited": true,
    "isDeleted": true,
    "overallVote": 0,
    "voteCount": 0,
    "replies": [
      {
        "id": "string",
        "commentContent": "string",
        "commenter": {
          "id": "string",
          "createdAt": "2023-12-01T12:14:01.360Z",
          "isDeleted": true,
          "username": "string",
          "password": "string",
          "email": "string",
          "role": "BASIC",
          "isVerified": true,
          "verified": true
        },
        "post": "string",
        "lastEditedAt": "2023-12-01T12:14:01.360Z",
        "createdAt": "2023-12-01T12:14:01.360Z",
        "isEdited": true,
        "isDeleted": true,
        "overallVote": 0,
        "voteCount": 0
      }
    ]
  }
]
```
* Delete a post (api/post/delete)
Delete (softly) a post
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:14:15.492Z",
  "isDeleted": true,
  "title": "string",
  "postContent": "string",
  "postImage": "string",
  "poster": "string",
  "forum": "string",
  "lastEditedAt": "2023-12-01T12:14:15.492Z",
  "tags": [
    "string"
  ],
  "inappropriate": true,
  "locked": true,
  "overallVote": 0,
  "voteCount": 0,
  "achievement": "string"
}
```

### Game
Game controller consist of basic CRUD endpoints as well as game-specific tag operations (e.g. add tag to a game).

* Get list of games (api/game/get-game-list)
Retrieve list of games (Optional : Filtering)
```json
[
  {
    "id": "string",
    "createdAt": "2023-12-01T12:14:31.959Z",
    "isDeleted": true,
    "gameName": "string",
    "gameDescription": "string",
    "gameIcon": "string",
    "overallRating": 0,
    "ratingCount": 0,
    "releaseDate": "2023-12-01T12:14:31.959Z",
    "forum": "string",
    "playerTypes": [
      "string"
    ],
    "genre": [
      "string"
    ],
    "production": "string",
    "duration": "string",
    "platforms": [
      "string"
    ],
    "artStyles": [
      "string"
    ],
    "developer": "string",
    "otherTags": [
      "string"
    ],
    "minSystemReq": "string",
    "allTags": [
      "string"
    ]
  }
]
```
* Add/create game (api/game/create)
Create a game with the provided game information
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:14:47.646Z",
  "isDeleted": true,
  "gameName": "string",
  "gameDescription": "string",
  "gameIcon": "string",
  "overallRating": 0,
  "ratingCount": 0,
  "releaseDate": "2023-12-01T12:14:47.646Z",
  "forum": "string",
  "playerTypes": [
    "string"
  ],
  "genre": [
    "string"
  ],
  "production": "string",
  "duration": "string",
  "platforms": [
    "string"
  ],
  "artStyles": [
    "string"
  ],
  "developer": "string",
  "otherTags": [
    "string"
  ],
  "minSystemReq": "string",
  "allTags": [
    "string"
  ]
}
```
* Add tag to a game (api/game/add-tag)
Add tag to the provided game
```json
{
  "gameId": "string",
  "addedTag": {
    "id": "string",
    "createdAt": "2023-12-01T12:15:19.361Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  }
}
```
* Get game detail (api/game/get-game)
Retrieve details of a game
```json
{
  "id": "string",
  "gameName": "string",
  "gameDescription": "string",
  "gameIcon": "string",
  "overallRating": 0,
  "ratingCount": 0,
  "releaseDate": "2023-12-01T12:15:31.519Z",
  "forum": "string",
  "playerTypes": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:15:31.519Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "genre": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:15:31.519Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "production": {
    "id": "string",
    "createdAt": "2023-12-01T12:15:31.519Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  },
  "duration": {
    "id": "string",
    "createdAt": "2023-12-01T12:15:31.519Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  },
  "platforms": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:15:31.519Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "artStyles": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:15:31.519Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "developer": {
    "id": "string",
    "createdAt": "2023-12-01T12:15:31.519Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  },
  "otherTags": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:15:31.519Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "minSystemReq": "string",
  "createdAt": "2023-12-01T12:15:31.519Z",
  "isDeleted": true
}
```
* Get tags of a game (api/game/get-all-tags)
Retrieve tags of a game
```json
{
  "playerTypes": [
    "string"
  ],
  "genre": [
    "string"
  ],
  "production": "string",
  "duration": "string",
  "platforms": [
    "string"
  ],
  "artStyles": [
    "string"
  ],
  "developer": "string",
  "otherTags": [
    "string"
  ]
}
```
* Get game by name (api/game/get-by-name)
Retrieve game detail by providing game name (instead of gameId)
```json
{
  "id": "string",
  "gameName": "string",
  "gameDescription": "string",
  "gameIcon": "string",
  "overallRating": 0,
  "ratingCount": 0,
  "releaseDate": "2023-12-01T12:16:05.050Z",
  "forum": "string",
  "playerTypes": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:16:05.050Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "genre": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:16:05.050Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "production": {
    "id": "string",
    "createdAt": "2023-12-01T12:16:05.050Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  },
  "duration": {
    "id": "string",
    "createdAt": "2023-12-01T12:16:05.050Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  },
  "platforms": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:16:05.050Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "artStyles": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:16:05.050Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "developer": {
    "id": "string",
    "createdAt": "2023-12-01T12:16:05.050Z",
    "isDeleted": true,
    "name": "string",
    "tagType": "GROUP",
    "color": "string"
  },
  "otherTags": [
    {
      "id": "string",
      "createdAt": "2023-12-01T12:16:05.050Z",
      "isDeleted": true,
      "name": "string",
      "tagType": "GROUP",
      "color": "string"
    }
  ],
  "minSystemReq": "string",
  "createdAt": "2023-12-01T12:16:05.050Z",
  "isDeleted": true
}
```
* Remove a tag from game (api/game/remove-tag)
Remove a tag from the specified game. Returns true if removing is successful, throws error otherwise.
```json
true
```

### Comment
Comment controller consist of basic CRUD endpoints as well as comment-specific endpoints (e.g. reply to a comment).

* Reply to a comment (api/comment/reply)
Add a reply to a comment
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:17:04.752Z",
  "isDeleted": true,
  "commentContent": "string",
  "commenter": "string",
  "post": "string",
  "parentComment": "string",
  "lastEditedAt": "2023-12-01T12:17:04.752Z",
  "overallVote": 0,
  "voteCount": 0
}
```
* Edit a comment (api/comment/edit)
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:17:18.154Z",
  "isDeleted": true,
  "commentContent": "string",
  "commenter": "string",
  "post": "string",
  "parentComment": "string",
  "lastEditedAt": "2023-12-01T12:17:18.154Z",
  "overallVote": 0,
  "voteCount": 0
}
```
* Create/add a comment (api/comment/create)
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:17:29.327Z",
  "isDeleted": true,
  "commentContent": "string",
  "commenter": "string",
  "post": "string",
  "parentComment": "string",
  "lastEditedAt": "2023-12-01T12:17:29.327Z",
  "overallVote": 0,
  "voteCount": 0
}
```
* Delete a comment (api/comment/delete)
Delete (softly) a comment
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:17:42.276Z",
  "isDeleted": true,
  "commentContent": "string",
  "commenter": "string",
  "post": "string",
  "parentComment": "string",
  "lastEditedAt": "2023-12-01T12:17:42.276Z",
  "overallVote": 0,
  "voteCount": 0
}
```

### Authorization (Auth)
Auth controller consist of authorization related endpoints such as register, login, forgot password, etc.

* Verification of reset code (api/auth/verify-reset-code)
Verify the reset code provided by the user
```json
"string"
```
* Register user (api/auth/register)
Endpoint that handles register operation
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:18:11.940Z",
  "isDeleted": true,
  "username": "string",
  "password": "string",
  "email": "string",
  "role": "BASIC",
  "isVerified": true,
  "verified": true
}
```
* Me endpoint (user authentication) (api/auth/me)
Returns user information based on the retrieved token
```json
{
  "username": "string",
  "id": "string",
  "email": "string",
  "role": "BASIC",
  "isVerified": true
}
```
* Login user (api/auth/login)
Endpoint that handles login operation
```json
{
  "user": {
    "username": "string",
    "id": "string",
    "email": "string",
    "role": "BASIC",
    "isVerified": true
  },
  "token": "string"
}
```
* Forgot password (api/auth/forgot-password)
Endpoint that handles forgot password operation (including sending mail, etc.)
```json
"string"
```
* Change password (api/auth/change-password)
Endpoint that handles change password operation (including old password matching). Returns true if change password request is sent, throws error otherwise.
```json
true
```

### Achievement
Achievement controller consist of achievement related CRUD endpoints as well as achievement-specific endpoints (e.g. grant achievement to a user)

* Update achievement (api/achievemet/update)
Edit information of an achievement
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:19:21.019Z",
  "isDeleted": true,
  "title": "string",
  "description": "string",
  "icon": "string",
  "type": "GAME",
  "game": "string"
}
```
* Grant achievement to a user (api/achievement/grant-achievement)
Give permission to a user to grant the provided achievement (specific to admins)
```json
[
  "string"
]
```
* Create an achievement (api/achievement/create)
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:19:47.552Z",
  "isDeleted": true,
  "title": "string",
  "description": "string",
  "icon": "string",
  "type": "GAME",
  "game": "string"
}
```
* Get game (type) achievements (api/achievement/get-game-achievements)
Get achievements of type "Game"
```json
[
  {
    "id": "string",
    "createdAt": "2023-12-01T12:20:07.190Z",
    "isDeleted": true,
    "title": "string",
    "description": "string",
    "icon": "string",
    "type": "GAME",
    "game": "string"
  }
]
```
* Delete achievement (api/achievement/delete)
Delete (softly) an achievement
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:20:18.638Z",
  "isDeleted": true,
  "title": "string",
  "description": "string",
  "icon": "string",
  "type": "GAME",
  "game": "string"
}
```
* Delete achievement by name (api/achievement/delete-by-name)
Delete (softly) an achievement with provided name (instead of achievementId)
```json
{
  "id": "string",
  "createdAt": "2023-12-01T12:20:31.845Z",
  "isDeleted": true,
  "title": "string",
  "description": "string",
  "icon": "string",
  "type": "GAME",
  "game": "string"
}
```

### Image
Image controller consists of single endpoint which is simply uploads the provided image to our server and returns the path of the image for further access

* Update image (api/image/upload)
```json
"string"
```

### User
User controller consist of endpoints which are used inside other endpoints through API calls in backend. In other words, these endpoints are used by backend developers, basic users of our web application don't directly access these endpoints. (Note : Reader can think "Profile" entity to be an abstraction of our "User" entity. Profile enpoints are open to outside users whereas user endpoints are not.)

* Change role of a user (api/user/change-role)
Returns true if changing role is successful, throws error otherwise.
```json
true
```
* Get list of users (api/user/get-all)
```json
[
  {
    "id": "string",
    "createdAt": "2023-12-01T12:22:08.649Z",
    "isDeleted": true,
    "username": "string",
    "password": "string",
    "email": "string",
    "role": "BASIC",
    "isVerified": true,
    "verified": true
  }
]
```
* Delete a user (api/user/delete)
Returns true if deletion is successful, throws error otherwise.
```json
true
```

