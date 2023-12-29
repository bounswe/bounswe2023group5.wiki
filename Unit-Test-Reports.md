<h2>Unit Test Coverage </h2>
<img width="1235" alt="test-coverage1" src="https://github.com/bounswe/bounswe2023group5/assets/112198215/d923fb3c-4b2f-4abc-a5ee-0d1636e721ae">
<img width="1153" alt="test-coverage" src="https://github.com/bounswe/bounswe2023group5/assets/112198215/a42b1ce8-e54f-4ac0-8661-d6ca449eca4a">

<h2>Unit Test Reports </h2>

<blockquote>
<details><summary><h4>Auth Service</h4></summary>

<details><summary><h4>1. testRegisterUser Method:</h4></summary>

**Test Case: Registering a New User**
<blockquote>
<ul>
<li>Functionality Tested: Registering a new user with valid credentials.</li>
<li>Tested Cases:
  <ul>
    <li>Valid registration request with a unique username and email.</li>
  </ul>
</li>
<li>Expected Outcome: The new user should be successfully registered with the provided credentials.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>2. testLoginUser Method:</h4></summary>

**Test Case: Logging In a User**
<blockquote>
<ul>
<li>Functionality Tested: Logging in a user with valid credentials.</li>
<li>Tested Cases:
  <ul>
    <li>Valid login request with correct email and password.</li>
  </ul>
</li>
<li>Expected Outcome: The user should be successfully logged in, and a valid token should be generated.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>3. testLoginUserInvalidPassword Method:</h4></summary>

**Test Case: Logging In with Invalid Password**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to log in with an incorrect password.</li>
<li>Tested Cases:
  <ul>
    <li>Valid login request with an incorrect password.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>4. testLoginUserNotFound Method:</h4></summary>

**Test Case: Logging In with Non-Existent User**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to log in with the email of a non-existent user.</li>
<li>Tested Cases:
  <ul>
    <li>Valid login request with an email that does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>
</details>
</blockquote>

<blockquote>
<details><summary><h4>User Service</h4></summary>

<details><summary><h4>1. testGetAllUsers Method:</h4></summary>

**Test Case: Retrieving All Users**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of all users.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get all users.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing all users should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>2. testGetAllUsersWithFilter Method:</h4></summary>

**Test Case: Retrieving Users with Filtering**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of users based on filtering criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get users with a specific username filter.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing users matching the filter criteria should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>3. testGetUserById Method:</h4></summary>

**Test Case: Retrieving a User by ID**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a user by their unique identifier.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get a user by a specific ID.</li>
  </ul>
</li>
<li>Expected Outcome: The user with the specified ID should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>4. testDeleteUserById Method:</h4></summary>

**Test Case: Deleting a User by ID**
<blockquote>
<ul>
<li>Functionality Tested: Deleting a user by their unique identifier.</li>
<li>Tested Cases:
  <ul>
    <li>Request to delete a user by a specific ID.</li>
  </ul>
</li>
<li>Expected Outcome: The user with the specified ID should be successfully marked as deleted.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>5. testGetUserByEmail Method:</h4></summary>

**Test Case: Retrieving a User by Email**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a user by their email address.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get a user by a specific email address.</li>
  </ul>
</li>
<li>Expected Outcome: The user with the specified email address should be returned.</li>
</ul>
</blockquote>

</details>
</details>
</blockquote>

<blockquote>
<details><summary><h4>Game Service</h4></summary>

<details><summary><h4> 1. testCreateGame Method:</h4></summary>

**Test Case: Creating a Game**
<blockquote>
<ul>
<li>Functionality Tested: Creating a new game and saving it in the repository.</li>
<li>Tested Cases:
  <ul>
    <li>Valid request with specified game details and tags.</li>
  </ul>
</li>
<li>Expected Outcome: The game should be successfully created and saved, and associated tags should be linked to the game.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 2. testGetGameTags Method:</h4></summary>

**Test Case: Retrieving Tags of a Game**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving all tags associated with a specified game.</li>
<li>Tested Cases:
  <ul>
    <li>Game exists, and it has associated tags.</li>
  </ul>
</li>
<li>Expected Outcome: The list of tags associated with the specified game should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 3. testAddGameTag Method:</h4></summary>

**Test Case: Adding a Tag to a Game**
<blockquote>
<ul>
<li>Functionality Tested: Adding a new tag to an existing game.</li>
<li>Tested Cases:
  <ul>
    <li>Valid request with a specified game and tag.</li>
  </ul>
</li>
<li>Expected Outcome: The tag should be successfully added to the specified game.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 4. testRemoveGameTag Method:</h4></summary>

**Test Case: Removing a Tag from a Game**
<blockquote>
<ul>
<li>Functionality Tested: Removing an existing tag from an existing game.</li>
<li>Tested Cases:
  <ul>
    <li>Valid request with a specified game and tag.</li>
  </ul>
</li>
<li>Expected Outcome: The tag should be successfully removed from the specified game.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 5. testRecommendationByGameId Method:</h4></summary>

**Test Case: Generating Game Recommendations Based on a Game**
<blockquote>
<ul>
<li>Functionality Tested: Generating a set of recommended games based on a specified game.</li>
<li>Tested Cases:
  <ul>
    <li>Game exists, and similar games are found in the database.</li>
  </ul>
</li>
<li>Expected Outcome: A set of recommended games should be returned based on the similarity score.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 6. testGetGameDetailWhenGameExists Method:</h4></summary>

**Test Case: Retrieving Game Details When Game Exists**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving detailed information about a game when it exists.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID exists.</li>
  </ul>
</li>
<li>Expected Outcome: Detailed information about the specified game should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 7. testGetGameByNameWhenGameExists Method:</h4></summary>

**Test Case: Retrieving Game Details by Name When Game Exists**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving detailed information about a game by name when it exists.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified name exists.</li>
  </ul>
</li>
<li>Expected Outcome: Detailed information about the specified game should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 8. testGetRecommendedGames Method:</h4></summary>

**Test Case: Retrieving Recommended Games for a User**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of recommended games for a specified user.</li>
<li>Tested Cases:
  <ul>
    <li>User exists, profile exists, and recommended games are found.</li>
  </ul>
</li>
<li>Expected Outcome: A list of recommended games for the specified user should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 9. testGetRecommendedGamesGuest Method:</h4></summary>

**Test Case: Retrieving Recommended Games for a Guest User**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of recommended games for a guest user.</li>
<li>Tested Cases:
  <ul>
    <li>Recommended games are found for guest users.</li>
  </ul>
</li>
<li>Expected Outcome: A list of recommended games for guest users should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 10. testEditGame Method:</h4></summary>

**Test Case: Editing Game Details**
<blockquote>
<ul>
<li>Functionality Tested: Editing details of an existing game.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID exists.</li>
    <li>Game details are successfully updated.</li>
  </ul>
</li>
<li>Expected Outcome: The specified game's details should be successfully updated.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 11. testEditGameWhenGameNotExists Method:</h4></summary>

**Test Case: Editing Game Details When Game Does Not Exist**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to edit details of a non-existent game.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 12. testDeleteGameWhenGameExists Method:</h4></summary>

**Test Case: Deleting an Existing Game**
<blockquote>
<ul>
<li>Functionality Tested: Deleting an existing game.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID exists.</li>
  </ul>
</li>
<li>Expected Outcome: The specified game should be successfully marked as deleted.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 13. testDeleteGameWhenGameNotExists Method:</h4></summary>

**Test Case: Deleting a Non-Existent Game**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to delete a game that does not exist.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 14. testChangePromotionStatusOfGame Method:</h4></summary>

**Test Case: Changing Promotion Status of a Game**
<blockquote>
<ul>
<li>Functionality Tested: Changing the promotion status of an existing game.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID exists.</li>
  </ul>
</li>
<li>Expected Outcome: The promotion status of the specified game should be successfully toggled.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 15. testChangePromotionStatusOfGameWhenGameNotExists Method:</h4></summary>

**Test Case: Changing Promotion Status of a Non-Existent Game**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to change the promotion status of a game that does not exist.</li>
<li>Tested Cases:
  <ul>
    <li>Game with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 16. testCalculateSimilarityScore Method:</h4></summary>

**Test Case: Calculating Similarity Score Between Games**
<blockquote>
<ul>
<li>Functionality Tested: Calculating the similarity score between two games based on their tags.</li>
<li>Tested Cases:
  <ul>
    <li>Games with specified tags are provided.</li>
  </ul>
</li>
<li>Expected Outcome: The similarity score between the two specified games should be calculated.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 17. testGetGames Method:</h4></summary>

**Test Case: Retrieving Filtered List of Games**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a filtered list of games based on specified criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Valid filter criteria provided.</li>
  </ul>
</li>
<li>Expected Outcome: A filtered list of games based on the specified criteria should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4> 18. testGetAllGames Method:</h4></summary>

**Test Case: Retrieving All Games**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving all games based on specified criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Valid filter criteria provided.</li>
  </ul>
</li>
<li>Expected Outcome: All games based on the specified criteria should be returned.</li>
</ul>
</blockquote>

</details>
</details>
</blockquote>
<blockquote>
<details><summary><h4>Tag Service</h4></summary>

<details><summary><h4>1. testGetAllTags Method:</h4></summary>

**Test Case: Retrieving All Tags**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving all tags based on specified criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Valid filter criteria provided.</li>
  </ul>
</li>
<li>Expected Outcome: All tags based on the specified criteria should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>2. testGetTagById Method:</h4></summary>

**Test Case: Retrieving Tag by ID**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a tag by its ID.</li>
<li>Tested Cases:
  <ul>
    <li>Tag with the specified ID exists.</li>
  </ul>
</li>
<li>Expected Outcome: The tag with the specified ID should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>3. testCreateTag Method:</h4></summary>

**Test Case: Creating a Tag**
<blockquote>
<ul>
<li>Functionality Tested: Creating a new tag and saving it in the repository.</li>
<li>Tested Cases:
  <ul>
    <li>Valid request with a specified tag name.</li>
    <li>Tag with the same name does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: The tag should be successfully created and saved in the repository.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>4. testCreateTagWithExistingName Method:</h4></summary>

**Test Case: Creating a Tag with an Existing Name**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to create a tag with a name that already exists.</li>
<li>Tested Cases:
  <ul>
    <li>Tag with the same name already exists.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>5. testUpdateTag Method:</h4></summary>

**Test Case: Updating Tag Details**
<blockquote>
<ul>
<li>Functionality Tested: Updating details of an existing tag.</li>
<li>Tested Cases:
  <ul>
    <li>Tag with the specified ID exists.</li>
  </ul>
</li>
<li>Expected Outcome: The specified tag's details should be successfully updated.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>6. testUpdateTagNotFound Method:</h4></summary>

**Test Case: Updating Tag Details When Tag Does Not Exist**
<blockquote>
<ul>
<li>Functionality Tested: Attempting to update details of a non-existent tag.</li>
<li>Tested Cases:
  <ul>
    <li>Tag with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>
</details>
</blockquote>

<blockquote>
<details><summary><h4>Forum Service</h4></summary>

<details><summary><h4> 1. banUser Method Tests:</h4></summary>

**Test Case 1: banUser_SuccessfullyBanned**
<blockquote>
<ul>
<li>Functionality Tested: Banning a user in a forum successfully.</li>
<li>Tested Cases:
  <ul>
    <li>Forum exists, user exists in the forum, and banning is successful.</li>
  </ul>
</li>
<li>Expected Outcome: The user should be successfully banned in the specified forum.</li>
</ul>
</blockquote>

**Test Case 2: banUser_ForumNotFound**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified forum doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Forum does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>
<details>
  <summary><h4> 2. unbanUser Method Tests:</h4></summary>

**Test Case 3: unbanUser_SuccessfullyUnbanned**
<blockquote>
  <ul>
    <li>Functionality Tested: Unbanning a user in a forum.</li>
    <li>Tested Cases:
      <ul>
        <li>Forum exists, user is banned in the forum, and unbanning is successful.</li>
      </ul>
    </li>
    <li>Expected Outcome: The user should be successfully unbanned in the specified forum.</li>
  </ul>
</blockquote>

**Test Case 4: unbanUser_ForumNotFound**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the specified forum doesn't exist.</li>
    <li>Tested Cases:
      <ul>
        <li>Forum does not exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>
</details>
</details>

<details><summary><h4>Group Service</h4></summary>

<details><summary><h4> 1. createGroup Method Tests:</h4></summary>

**Test Case 1: createGroup_Success**
<blockquote>
<ul>
<li>Functionality Tested: Creating a group.</li>
<li>Tested Cases:
  <ul>
    <li>Group title is unique.</li>
    <li>Tags exist and are associated with the group.</li>
    <li>Game exists and is associated with the group.</li>
  </ul>
</li>
<li>Expected Outcome: The group should be successfully created with the specified details.</li>
</ul>
</blockquote>

**Test Case 2: createGroup_GroupWithTitleExists_ThrowsBadRequestException**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the group title already exists.</li>
<li>Tested Cases:
  <ul>
    <li>Group with the same title already exists.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 3: createGroup_TagNotFound_ThrowsResourceNotFoundException**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when a specified tag is not found.</li>
<li>Tested Cases:
  <ul>
    <li>Tag specified in the request is not found.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

<details>
  <summary><h4> 2. getAllGroups Method Tests:</h4></summary>

**Test Case 4: testGetAllGroups**
<blockquote>
  <ul>
    <li>Functionality Tested: Retrieving all groups based on filter criteria.</li>
    <li>Tested Cases:
      <ul>
        <li>Filter by title, sort by creation date, descending order, excluding deleted groups.</li>
      </ul>
    </li>
    <li>Expected Outcome: List of groups should be retrieved based on the specified filter.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 3. getGroupById Method Tests:</h4></summary>

**Test Case 5: testGetGroupById**
<blockquote>
  <ul>
    <li>Functionality Tested: Retrieving detailed information about a group by its ID.</li>
    <li>Tested Cases:
      <ul>
        <li>Group ID exists, user is a member, and user has a profile.</li>
      </ul>
    </li>
    <li>Expected Outcome: Detailed information about the group should be retrieved.</li>
  </ul>
</blockquote>

**Test Case 6: testGetGroupByIdNotFound**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the specified group ID is not found.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID does not exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 4. deleteGroup Method Tests:</h4></summary>



**Test Case 7: testDeleteGroupByTitle**
<blockquote>
  <ul>
    <li>Functionality Tested: Deleting a group by its title.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified title exists.</li>
      </ul>
    </li>
    <li>Expected Outcome: The group should be successfully deleted.</li>
  </ul>
</blockquote>

**Test Case 8: testDeleteGroupNotFound**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the specified group is not found.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified title does not exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 5. updateGroup Method Tests:</h4></summary>

**Test Case 9: testUpdateGroup**
<blockquote>
  <ul>
    <li>Functionality Tested: Updating details of a group.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID exists.</li>
      </ul>
    </li>
    <li>Expected Outcome: The group details should be successfully updated.</li>
  </ul>
</blockquote>

**Test Case 10: testUpdateGroupNotFound**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the specified group is not found.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID does not exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 11: testUpdateGroupInvalidQuota**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the new quota is invalid.</li>
    <li>Tested Cases:
      <ul>
        <li>Quota is less than the current number of members.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 6. joinGroup Method Tests:</h4></summary>

**Test Case 12: testJoinGroup_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Joining a public group.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID is public.</li>
      </ul>
    </li>
    <li>Expected Outcome: User should successfully join the group.</li>
  </ul>
</blockquote>

**Test Case 13: testJoinPrivateGroup**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when attempting to join a private group.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID is private.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 14: testJoinFullGroup**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when attempting to join a full group.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID has reached its quota.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 7. leaveGroup Method Tests:</h4></summary>

**Test Case 15: testLeaveGroup_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Leaving a group.</li>
    <li>Tested Cases:
      <ul>
        <li>User is a member of the group.</li>
      </ul>
    </li>
    <li>Expected Outcome: User should successfully leave the group.</li>
  </ul>
</blockquote>

**Test Case 16: testLeaveGroupNotFound**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the specified group ID is not found.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID does not exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 8. applyGroup Method Tests:</h4></summary>
<blockquote>

**Test Case 17: testApplyGroup**
<blockquote>
  <ul>
    <li>Functionality Tested: Applying to join a group.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID is private.</li>
      </ul>
    </li>
    <li>Expected Outcome: User should successfully apply to join the group.</li>
  </ul>
</blockquote>

**Test Case 18: testApplyGroupNotFound**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the specified group ID is not found.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID does not exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 19: testApplyGroupPublicGroup**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when attempting to apply to join a public group.</li>
    <li>Tested Cases:
      <ul>
        <li>Group with the specified ID is public.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 20: testApplyGroupAlreadyMember**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the user is already a member of the group.</li>
    <li>Tested Cases:
      <ul>
        <li>User is already a member of the group.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 21: testApplyGroupBannedMember**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the user is banned from the group.</li>
    <li>Tested Cases:
      <ul>
        <li>User is banned from the group.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 22: testApplyGroupPendingRequest**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the user already has a pending application for the group.</li>
    <li>Tested Cases:
      <ul>
        <li>User already has a pending application for the group.</li>
      </ul>
    </li>
    <li>Expected Outcome: BadRequestException should be thrown.</li>
  </ul>
</blockquote>
</details>
</details>
</blockquote>

<blockquote>
<details><summary><h4>Comment Service</h4></summary>

<details><summary><h4> 1. createComment Method Tests:</h4></summary>

**Test Case 1: createComment_SuccessfulCreation**
<blockquote>
<ul>
<li>Functionality Tested: Creating a comment on a post successfully.</li>
<li>Tested Cases:
  <ul>
    <li>Post exists, profile exists, and comment creation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: A new comment should be successfully created and saved.</li>
</ul>
</blockquote>

**Test Case 2: createComment_PostNotFound**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified post doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Post does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 2. replyComment Method Tests:</h4></summary>

**Test Case 3: replyComment_SuccessfulReply**
<blockquote>
<ul>
<li>Functionality Tested: Replying to a comment on a post.</li>
<li>Tested Cases:
  <ul>
    <li>Parent comment exists, profile exists, and reply comment creation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: A reply to the comment should be successfully created and saved.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 3. editComment Method Tests:</h4></summary>

**Test Case 4: editComment_SuccessfulEdit**
<blockquote>
<ul>
<li>Functionality Tested: Editing an existing comment.</li>
<li>Tested Cases:
  <ul>
    <li>Comment exists and edit operation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: The comment should be successfully edited and updated.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 4. deleteComment Method Tests:</h4></summary>

**Test Case 5: deleteComment_SuccessfulDeletion**
<blockquote>
<ul>
<li>Functionality Tested: Deleting an existing comment.</li>
<li>Tested Cases:
  <ul>
    <li>Comment exists and deletion operation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: The comment should be successfully marked as deleted.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 5. getUserCommentList Method Tests:</h4></summary>

**Test Case 6: getUserCommentList_SuccessfulRetrieval**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of comments made by a user.</li>
<li>Tested Cases:
  <ul>
    <li>User has made comments and retrieval operation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: A list of comments made by the user should be successfully retrieved.</li>
</ul>
</blockquote>
</details>

</details>
</blockquote>

<blockquote>
<details><summary><h4>Review Service</h4></summary>

<details><summary><h4>1. GetAllReviews Method Tests:</h4></summary>

**Test Case 1: GetAllReviews_ReturnsAllReviews**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving all reviews based on provided filters.</li>
<li>Tested Cases:
  <ul>
    <li>Filters set for gameId, reviewedBy, withDeleted, sortBy, and sortDirection.</li>
    <li>Valid return of review list from the repository.</li>
  </ul>
</li>
<li>Expected Outcome: A non-null list of GetAllReviewsResponseDto is returned.</li>
</ul>
</blockquote>
</details>

<details><summary><h4>2. GetReview Method Tests:</h4></summary>

**Test Case 2: GetReview_ReturnsReview**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a single review by its ID.</li>
<li>Tested Cases:
  <ul>
    <li>Review with the specified ID exists.</li>
  </ul>
</li>
<li>Expected Outcome: A non-null GetAllReviewsResponseDto corresponding to the given ID is returned.</li>
</ul>
</blockquote>

**Test Case 3: GetReview_ReviewNotFound**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified review ID does not exist.</li>
<li>Tested Cases:
  <ul>
    <li>Review with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4>3. AddReview Method Tests:</h4></summary>

**Test Case 4: AddReview_SuccessfullyAdded**
<blockquote>
<ul>
<li>Functionality Tested: Successfully adding a new review.</li>
<li>Tested Cases:
  <ul>
    <li>Valid review data is provided.</li>
  </ul>
</li>
<li>Expected Outcome: The review should be successfully added and returned.</li>
</ul>
</blockquote>
</details>

<details><summary><h4>4. UpdateReview Method Tests:</h4></summary>

**Test Case 5: UpdateReview_SuccessfullyUpdated**
<blockquote>
<ul>
<li>Functionality Tested: Successfully updating an existing review.</li>
<li>Tested Cases:
  <ul>
    <li>Review exists and valid update data is provided.</li>
  </ul>
</li>
<li>Expected Outcome: Review should be successfully updated.</li>
</ul>
</blockquote>

**Test Case 6: UpdateReview_ReviewNotFound**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the review to update is not found.</li>
<li>Tested Cases:
  <ul>
    <li>Review with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4>5. DeleteReview Method Tests:</h4></summary>

**Test Case 7: DeleteReview_SuccessfullyDeleted**
<blockquote>
<ul>
<li>Functionality Tested: Successfully deleting a review.</li>
<li>Tested Cases:
  <ul>
    <li>Review exists for the given ID.</li>
  </ul>
</li>
<li>Expected Outcome: Review should be successfully deleted.</li>
</ul>
</blockquote>

**Test Case 8: DeleteReview_ReviewNotFound**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the review to delete is not found.</li>
<li>Tested Cases:
  <ul>
    <li>Review with the specified ID does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

</details>
</blockquote>

<blockquote>
<details><summary><h4>Profile Service</h4></summary>

<details><summary><h4> 1. Edit Profile Method Tests:</h4></summary>

**Test Case 1: editProfile_SuccessfulEdit**
<blockquote>
<ul>
<li>Functionality Tested: Editing a user's profile successfully.</li>
<li>Tested Cases:
  <ul>
    <li>Profile exists and edit operation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: The profile should be successfully updated.</li>
</ul>
</blockquote>

**Test Case 2: editProfile_ProfileNotFound**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified profile doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Profile does not exist.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 2. Add Game to Profile Method Tests:</h4></summary>

**Test Case 3: addGameToProfile_SuccessfulAddition**
<blockquote>
<ul>
<li>Functionality Tested: Adding a game to a user's profile.</li>
<li>Tested Cases:
  <ul>
    <li>Profile and game exist, and addition operation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: The game should be successfully added to the profile.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 3. Remove Game from Profile Method Tests:</h4></summary>

**Test Case 4: removeGameFromProfile_SuccessfulRemoval**
<blockquote>
<ul>
<li>Functionality Tested: Removing a game from a user's profile.</li>
<li>Tested Cases:
  <ul>
    <li>Profile and game exist, and removal operation is successful.</li>
  </ul>
</li>
<li>Expected Outcome: The game should be successfully removed from the profile.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 4. Get Profile Method Tests:</h4></summary>

**Test Case 5: getProfile_PrivateProfileAccessDenied**
<blockquote>
<ul>
<li>Functionality Tested: Accessing a private profile by a non-owner and non-admin user.</li>
<li>Tested Cases:
  <ul>
    <li>Profile is private, and accessed by a non-owner and non-admin user.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 6: getProfile_SuccessfulRetrieval**
<blockquote>
<ul>
<li>Functionality Tested: Successfully retrieving a public profile.</li>
<li>Tested Cases:
  <ul>
    <li>Profile is public and accessible.</li>
  </ul>
</li>
<li>Expected Outcome: The profile should be successfully retrieved.</li>
</ul>
</blockquote>
</details>

</details>


<details><summary><h4>Achievement Service</h4></summary>

<details><summary><h4> 1. createAchievement Method Tests:</h4></summary>

**Test Case 1: testCreateAchievement_GameAchievement_Success**
<blockquote>
<ul>
<li>Functionality Tested: Creating a game achievement successfully.</li>
<li>Tested Cases:
  <ul>
    <li>Game exists. No existing achievements with the same title.</li>
  </ul>
</li>
<li>Expected Outcome: The game achievement should be successfully created.
</li>
</ul>
</blockquote>

**Test Case 2: testCreateAchievement_MetaAchievement_Success**
<blockquote>
<ul>
<li>Functionality Tested: Creating a meta achievement successfully.</li>
<li>Tested Cases:
  <ul>
    <li>No existing achievements with the same title.</li>
  </ul>
</li>
<li>Expected Outcome: The meta achievement should be successfully created.</li>
</ul>
</blockquote>
</details>
<details>
  <summary><h4> 2. updateAchievement Method Tests:</h4></summary>

**Test Case 3: testUpdateAchievement_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Updating an achievement successfully.</li>
    <li>Tested Cases:
      <ul>
        <li>Achievement exists, and is not deleted.</li>
      </ul>
    </li>
    <li>Expected Outcome: The achievement should be successfully updated with the new fields.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 3. deleteAchievement Method Tests:</h4></summary>

**Test Case 4: testDeleteAchievementById_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Deleting an achievement by ID successfully.</li>
    <li>Tested Cases:
      <ul>
        <li>Achievement exists, and is not deleted.</li>
      </ul>
    </li>
    <li>Expected Outcome: The achievement should be successfully marked as deleted.</li>
  </ul>
</blockquote>

**Test Case 5: testDeleteAchievement_NotFoundById**
<blockquote>
  <ul>
    <li>Functionality Tested: Handling the case when the achievement is not found by ID.</li>
    <li>Tested Cases:
      <ul>
        <li>Achievement does not exist or already deleted.</li>
      </ul>
    </li>
    <li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
  </ul>
</blockquote>

**Test Case 6: testDeleteAchievementByNameAndGame_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Deleting an achievement by name and game successfully.</li>
    <li>Tested Cases:
      <ul>
        <li>Achievement exists, game exists, and the achievement is linked to the given game.</li>
      </ul>
    </li>
    <li>Expected Outcome: The achievement should be successfully marked as deleted.</li>
  </ul>
</blockquote>

</details>

<details>
  <summary><h4> 4. grantAchievement Method Tests:</h4></summary>

**Test Case 7: testGrantAchievement_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Granting an achievement successfully.</li>
    <li>Tested Cases:
      <ul>
        <li>Achievement and user exist.</li>
      </ul>
    </li>
    <li>Expected Outcome: The achievement should be successfully granted to the user.</li>
  </ul>
</blockquote>
</details>

<details>
  <summary><h4> 5. getGameAchievements Method Tests:</h4></summary>

**Test Case 8: testGetGameAchievements_Success**
<blockquote>
  <ul>
    <li>Functionality Tested: Retrieving achievements for a game successfully.</li>
    <li>Tested Cases:
      <ul>
        <li>Game exists.</li>
      </ul>
    </li>
    <li>Expected Outcome: The list of achievements for the specified game should be retrieved successfully.</li>
  </ul>
</blockquote>
</details>

</details>
</blockquote>

<blockquote>
<details><summary><h4>Post Service</h4></summary>

<details><summary><h4>1. testGetPostList_Success Method:</h4></summary>

**Test Case: Retrieving List of Posts**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of posts based on filter criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get a list of posts with a specific filter.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing posts based on the filter criteria should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>2. testGetPostById_Success Method:</h4></summary>

**Test Case: Retrieving Post by ID**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a post by its unique identifier.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get a post by a specific ID.</li>
    <li>Request to get a post with a non-existing ID (Not Found).</li>
  </ul>
</li>
<li>Expected Outcome: The post with the specified ID should be returned. If the post ID does not exist, a ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>3. testCreatePost_Success Method:</h4></summary>

**Test Case: Creating a Post**
<blockquote>
<ul>
<li>Functionality Tested: Creating a new post.</li>
<li>Tested Cases:
  <ul>
    <li>Request to create a post with valid data.</li>
  </ul>
</li>
<li>Expected Outcome: The post should be successfully created and returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>4. testEditPost_Success Method:</h4></summary>

**Test Case: Editing a Post**
<blockquote>
<ul>
<li>Functionality Tested: Editing an existing post.</li>
<li>Tested Cases:
  <ul>
    <li>Request to edit a post with valid data.</li>
  </ul>
</li>
<li>Expected Outcome: The post should be successfully edited and returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>5. testDeletePost_Success Method:</h4></summary>

**Test Case: Deleting a Post**
<blockquote>
<ul>
<li>Functionality Tested: Deleting an existing post.</li>
<li>Tested Cases:
  <ul>
    <li>Request to delete a post with a valid ID.</li>
  </ul>
</li>
<li>Expected Outcome: The post should be successfully marked as deleted and returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>6. testGetUserPostList_Success Method:</h4></summary>

**Test Case: Retrieving User's Post List**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of posts belonging to a specific user.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get a list of posts for a specific user.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing posts belonging to the specified user should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>7. testGetCommentList_Success Method:</h4></summary>

**Test Case: Retrieving Post Comments**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving comments associated with a specific post.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get comments for a specific post.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing comments for the specified post should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>8. testGetHomePagePostsOfUser_Success Method:</h4></summary>

**Test Case: Retrieving Homepage Posts for a User**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving posts for a user's homepage based on filtering criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get homepage posts for a user with valid data.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing homepage posts for the specified user should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>9. testGetHomePagePostsOfUser_Success_Group_Forum Method:</h4></summary>

**Test Case: Retrieving Homepage Posts for a User with Group Forum**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving posts for a user's homepage with a group forum.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get homepage posts for a user with a group forum and specific sorting criteria.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing homepage posts for the specified user should be returned, considering the group forum and sorting criteria.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>10. testGetHomePagePostsOfGuest_Success Method:</h4></summary>

**Test Case: Retrieving Homepage Posts for a Guest User**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving posts for a guest user's homepage based on filtering criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get homepage posts for a guest user with valid data.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing homepage posts for a guest user should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>11. testGetHomePagePostsOfGuest_Success_Group_Forum Method:</h4></summary>

**Test Case: Retrieving Homepage Posts for a Guest User with Group Forum**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving posts for a guest user's homepage with a group forum.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get homepage posts for a guest user with a group forum and specific sorting criteria.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing homepage posts for a guest user should be returned, considering the group forum and sorting criteria.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>12. testGetHomepagePosts_UserNotFound Method:</h4></summary>

**Test Case: Handling User Not Found Exception**
<blockquote>
<ul>
<li>Functionality Tested: Handling the scenario when the user is not found during the retrieval of homepage posts.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get homepage posts for a user, but the user is not found.</li>
  </ul>
</li>
<li>Expected Outcome: A ResourceNotFoundException should be thrown when the user is not found.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>13. testGetHomepagePosts_Guest Method:</h4></summary>

**Test Case: Retrieving Homepage Posts for a Guest User**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving homepage posts for a guest user.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get homepage posts for a guest user without a user ID.</li>
  </ul>
</li>
<li>Expected Outcome: Homepage posts for a guest user should be retrieved without interacting with the user repository.</li>
</ul>
</blockquote>

</details>
</details>
</blockquote>

<blockquote>
<details><summary><h4>Vote Service</h4></summary>

<details><summary><h4>1. testGetAllVotes Method:</h4></summary>

**Test Case: Retrieving All Votes**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving all votes based on filter criteria.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get all votes with a specific filter.</li>
  </ul>
</li>
<li>Expected Outcome: A list containing all votes based on the filter criteria should be returned.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>2. testGetVote Method:</h4></summary>

**Test Case: Retrieving a Vote by ID**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a vote by its unique identifier.</li>
<li>Tested Cases:
  <ul>
    <li>Request to get a vote by a specific ID.</li>
    <li>Request to get a vote with a non-existing ID (Not Found).</li>
  </ul>
</li>
<li>Expected Outcome: The vote with the specified ID should be returned. If the vote ID does not exist, a ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>3. testAddVote Method:</h4></summary>

**Test Case: Adding a Vote**
<blockquote>
<ul>
<li>Functionality Tested: Adding a new vote.</li>
<li>Tested Cases:
  <ul>
    <li>Request to add a vote with valid data.</li>
    <li>Request to add a vote for a review, comment, and post with different scenarios.</li>
  </ul>
</li>
<li>Expected Outcome: The vote should be successfully added and returned. Additional scenarios for adding votes for different types (review, comment, post) should be considered.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>4. testAddVoteResourceNotFound Method:</h4></summary>

**Test Case: Handling Resource Not Found Exception on Adding a Vote**
<blockquote>
<ul>
<li>Functionality Tested: Handling the scenario when the resource for which the vote is being added is not found.</li>
<li>Tested Cases:
  <ul>
    <li>Request to add a vote for a non-existing resource.</li>
  </ul>
</li>
<li>Expected Outcome: A ResourceNotFoundException should be thrown when the resource is not found.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>5. testDeleteVote Method:</h4></summary>

**Test Case: Deleting a Vote**
<blockquote>
<ul>
<li>Functionality Tested: Deleting an existing vote.</li>
<li>Tested Cases:
  <ul>
    <li>Request to delete a vote with a valid ID.</li>
    <li>Request to delete a non-existing vote (Not Found).</li>
  </ul>
</li>
<li>Expected Outcome: The vote should be successfully deleted, and a boolean result should be returned. If the vote ID does not exist, a ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

</details>

<details><summary><h4>6. testDeleteVoteResourceNotFound Method:</h4></summary>

**Test Case: Handling Resource Not Found Exception on Deleting a Vote**
<blockquote>
<ul>
<li>Functionality Tested: Handling the scenario when the vote to be deleted is not found.</li>
<li>Tested Cases:
  <ul>
    <li>Request to delete a non-existing vote.</li>
  </ul>
</li>
<li>Expected Outcome: A ResourceNotFoundException should be thrown when the vote is not found.</li>
</ul>
</blockquote>

</details>

</details>
</blockquote>

<blockquote>
<details><summary><h4>Character Service</h4></summary>

<details><summary><h4> 1. createCharacter Method Tests:</h4></summary>

**Test Case 1: testCreateCharacterWithValidData**
<blockquote>
<ul>
<li>Functionality Tested: Creating a character with valid data.</li>
<li>Tested Cases:
  <ul>
    <li>Valid game ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: The character should be successfully created.</li>
</ul>
</blockquote>

**Test Case 2: testCreateCharacterWithEmptyGames**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the games list is empty.</li>
<li>Tested Cases:
  <ul>
    <li>Empty games list provided.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 3: testCreateCharacterWithNonExistentGame**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified game doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Non-existent game ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

**Test Case 4: testCreateCharacterWithNullRequest**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the request is null.</li>
<li>Tested Cases:
  <ul>
    <li>Null request provided.</li>
  </ul>
</li>
<li>Expected Outcome: NullPointerException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 2. updateCharacter Method Tests:</h4></summary>

**Test Case 5: testUpdateCharacterWithValidData**
<blockquote>
<ul>
<li>Functionality Tested: Updating a character with valid data.</li>
<li>Tested Cases:
  <ul>
    <li>Valid character ID and valid update request.</li>
  </ul>
</li>
<li>Expected Outcome: The character should be successfully updated.</li>
</ul>
</blockquote>

**Test Case 6: testUpdateCharacterWithValidBlankData**
<blockquote>
<ul>
<li>Functionality Tested: Updating a character with valid blank data.</li>
<li>Tested Cases:
  <ul>
    <li>Valid character ID and update request with blank fields.</li>
  </ul>
</li>
<li>Expected Outcome: The character should be successfully updated.</li>
</ul>
</blockquote>

**Test Case 7: testUpdateCharacterNonExistentCharacter**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified character doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Non-existent character ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

**Test Case 8: testUpdateCharacterWithBlankName**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the updated character has a blank name.</li>
<li>Tested Cases:
  <ul>
    <li>Blank name provided in the update request.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 9: testUpdateCharacterWithBlankIcon**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the updated character has a blank icon.</li>
<li>Tested Cases:
  <ul>
    <li>Blank icon provided in the update request.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 10: testUpdateCharacterWithBlankDescription**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the updated character has a blank description.</li>
<li>Tested Cases:
  <ul>
    <li>Blank description provided in the update request.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 11: testUpdateCharacterWithEmptyGamesList**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the updated character has an empty games list.</li>
<li>Tested Cases:
  <ul>
    <li>Empty games list provided in the update request.</li>
  </ul>
</li>
<li>Expected Outcome: BadRequestException should be thrown.</li>
</ul>
</blockquote>

**Test Case 12: testUpdateCharacterWithNonExistentGame**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the updated character has a non-existent game in the games list.</li>
<li>Tested Cases:
  <ul>
    <li>Non-existent game ID provided in the update request.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

**Test Case 13: testUpdateCharacterWithNullRequest**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the update request is null.</li>
<li>Tested Cases:
  <ul>
    <li>Null update request provided.</li>
  </ul>
</li>
<li>Expected Outcome: NullPointerException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 3. deleteCharacter Method Tests:</h4></summary>

**Test Case 14: testDeleteCharacterWithValidId**
<blockquote>
<ul>
<li>Functionality Tested: Deleting a character with a valid ID.</li>
<li>Tested Cases:
  <ul>
    <li>Valid character ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: The character should be marked as deleted.</li>
</ul>
</blockquote>

**Test Case 15: testDeleteNonExistentCharacter**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified character doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Non-existent character ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>

**Test Case 16: testDeleteCharacterAlreadyDeleted**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when trying to delete an already deleted character.</li>
<li>Tested Cases:
  <ul>
    <li>Character with "isDeleted" flag set to true.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 4. getGameCharacters Method Tests:</h4></summary>

**Test Case 17: testGetGameCharactersWithValidGameId**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving characters for a valid game ID.</li>
<li>Tested Cases:
  <ul>
    <li>Valid game ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: List of characters for the specified game should be returned.</li>
</ul>
</blockquote>

**Test Case 18: testGetGameCharactersWithNonExistentGameId**
<blockquote>
<ul>
<li>Functionality Tested: Handling the case when the specified game doesn't exist.</li>
<li>Tested Cases:
  <ul>
    <li>Non-existent game ID provided.</li>
  </ul>
</li>
<li>Expected Outcome: ResourceNotFoundException should be thrown.</li>
</ul>
</blockquote>
</details>
</details>
</blockquote>

<blockquote>
<details><summary><h4>Notification Service</h4></summary>

<details><summary><h4> 1. getNotificationList Method Tests:</h4></summary>

**Test Case 1: testGetNotificationList**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving a list of notifications based on the provided filter.</li>
<li>Tested Cases:
  <ul>
    <li>Filtering notifications by unread status.</li>
  </ul>
</li>
<li>Expected Outcome: The list of notifications matching the filter should be returned.</li>
</ul>
</blockquote>

**Test Case 2: testGetNotificationListWithNullFilter**
<blockquote>
<ul>
<li>Functionality Tested: Retrieving all notifications when the filter is null.</li>
<li>Tested Cases:
  <ul>
    <li>Null filter provided.</li>
  </ul>
</li>
<li>Expected Outcome: All notifications for the specified user should be returned.</li>
</ul>
</blockquote>
</details>

<details><summary><h4> 2. createNotification Method Tests:</h4></summary>

**Test Case 3: testCreateNotification**
<blockquote>
<ul>
<li>Functionality Tested: Creating a new notification based on the provided request.</li>
<li>Tested Cases:
  <ul>
    <li>Valid request with a specified user.</li>
  </ul>
</li>
<li>Expected Outcome: The notification should be successfully created and saved.</li>
</ul>
</blockquote>
</details>
</details>
</blockquote>



 