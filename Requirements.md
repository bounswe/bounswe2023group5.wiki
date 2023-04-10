## Glossary
<div>
    <ul>
       <li> <b> Admin: User with additional privileges in the system. Some of the privileges that admins have are banning a user, banning a post, creating a game page.</li>
       <li> <b> Authentication: The process or action of verifying the identity of a user in order to hand them the permission of access to the platform.</li>
       <li> <b> Comment: Responses given by registered users to a post.</li>
       <li> <b> Comment Owner: User that composed the relevant comment(s) </li>
       <li> <b> Downvote: A type of user feedback that indicates disapproval or dissatisfaction with a particular post or comment.</li>
       <li> <b> Event: A planned public or social occasion that may occur online or physical (offline)</li>
       <li> <b> Event Organizer: The person or company that created an event page.</li>
       <li> <b> Forum Entry: A page where user posts some content and other users rate and comment on it.</li>
       <li> <b> Forum Page: The page where all forum entries for related game resides.</li>
       <li> <b> Forum: A section of the platform where users can create and participate in discussions about various topics related to gaming.</li>
       <li> <b> Game Developer: The person or company that developed at least one game which is registered on the platform</li>
       <li> <b> GeoTagging: the process of adding geographical identification to various media such as videos, photos or websites </li>
       <li> <b> Group member: A participant in the group.</li>
       <li> <b> Group moderator: A group member with extra powers that concern group membership and moderation.</li>
       <li> <b> Group tag: A predefined identifier used to categorize groups.</li>
       <li> <b> Group: Voluntary community of users who wish to interact with each other about a common, defined subject.</li>
       <li> <b> Guest user: A user who has not signed up to the system.</li>
       <li> <b> Moderator: A user who is responsible for overseeing and maintaining a specific forum.</li>
       <li> <b> Notification: A message that will show up in user's inbox that user can read anytime.</li>
       <li> <b> Post: A unit of content that allows users to share their knowledge, opinions, and experiences related to gaming, and to engage with other like-minded individuals in a discussion about their favorite games.</li>
       <li> <b> Post Owner: User that created the relevant post(s) </li>
       <li> <b> Private group: A group which can limit people who can join by an application process.</li>
       <li> <b> Promoter: Creator of the promoted forum page</li>
       <li> <b> Promoting: Giving a forum entry more priority</li>
       <li> <b> Public group: A group which anyone who’d like to join can join</li>
       <li> <b> Report: Activity that is constituted by a user that wants to acknowledge admins that a post or comment does not follow application and/or community standards and violates predetermined rules about moral aspects </li>
       <li> <b> System: The video game review platform.</li>
       <li> <b> Tag: A descriptive keyword or phrase that is added to a post by the user who created it. It is meant to help categorize and organize the post, and make it easier for other users to find it when searching for content related to specific games, genres, or topics.</li>
       <li> <b> Upvote: A type of user feedback that indicates approval or support for a particular post or comment.</li>
       <li> <b> User: A user who has signed up to the system.</li>
       <li> <b> Visitor: A person who has entered the system either as a guest or as an user and is using the system services.</li>
    </ul>
</div>

## Functional Requirements

<details><summary><h3>1.1 User Requirements</h3></summary><blockquote>
<details><summary> <b>1.1.1 Authentication</b></summary><blockquote>
<details><summary><b>1.1.1.1 Sign up </b></summary>
    <ul>
       <li> 1.1.1.1.1 Users shall provide a unique username, email, and a valid password to sign up.</li>
       <li> 1.1.1.1.2 Sign up shall be verified via email</li>
    </ul>
</details>
<details><summary><b>1.1.1.2 Login</b></summary>
    <ul>
       <li> 1.1.1.2.1 Users shall provide their usernames(or email) and passwords to login
 </li>
    </ul>
</details>
<details><summary><b>1.1.1.3 Sign Out</b></summary>
    <ul>
       <li> 1.1.1.3.1 Users shall be able to sign out from their account.
 </li>
    </ul>
</details>
<details><summary><b>1.1.1.4 Change Password</b></summary>
    <ul>
       <li> 1.1.1.4.1 Users should be able to change their passwords.
 </li>
    </ul>
</details>
<details><summary><b>1.1.1.4 Forgot Password</b></summary>
    <ul>
       <li> 1.1.1.4.1 Users shall enter their emails to get a password reset link via email. After clicking on the reset link, on the opened page, users shall enter their new passwords. 
 </li>
    </ul>
</details>
<details><summary><b>1.1.1.5 Delete Account</b></summary>
    <ul>
       <li> 1.1.1.5.1 Users should be able to delete their accounts
 </li>
    </ul>
</details>
</blockquote></details>
<details><summary> <b>1.1.2 Profile </b></summary>
  <ul>
       <li> 1.1.2.1 Users shall have a profile page </li>
       <li> 1.1.2.2 Users should be able to edit their profile photos, names, usernames </li>
       <li> 1.1.2.3 Users should be able to list the games they played. They should be able to add and delete games from that list</li>
       <li> 1.1.2.4 Users should be able to put a link of their game store accounts </li>
       <li> 1.1.2.5 Users should be able to see their last activities</li>
       <li> 1.1.2.6 Users should be able to make their profile private or public </li>
       <li> 1.1.2.7 Users should be able to see list their achievements </li>
    </ul>
  </details>

<details><summary><b>1.1.3 Group</b></summary><blockquote>
<details><summary><b>1.1.3.1 Group Creation</b></summary>
    <ul>
       <li> 1.1.3.1.1 Users shall be able to create a group </li>
       <li> 1.1.3.1.2 Users shall add a title to the group </li>
       <li> 1.1.3.1.3 Users shall add a description to the group to convey information like the aim of the group and expectation from members
 </li>
       <li> 1.1.3.1.4 Users shall be able to add group tags to the group </li>
       <li> 1.1.3.1.5 Users shall be able to choose a game to be associated with the group</li>
       <li> 1.1.3.1.6 Users shall choose the membership policy of the group (private, public)
 </li>
       <li> 1.1.3.1.7 Users shall be able to choose a member quota for the group
 </li>
</ul>
</details>
<details><summary><b>1.1.3.2 Group Finding</b></summary>
    <ul>
       <li> 1.1.3.2.1 Users shall view a list of groups
 </li>
       <li> 1.1.3.2.2 Users shall be able to filter groups by name </li>
       <li> 1.1.3.2.3 Users shall be able to filter groups by tag
</li>
       <li> 1.1.3.2.4 Users shall be able to filter groups by game
 </li>
       <li> 1.1.3.2.5 Users shall be able to filter groups by membership policy

 </li>
       <li> 1.1.3.2.6 Users shall be able to sort groups by popularity

 </li>
       <li> 1.1.3.2.7 Users shall be able to sort groups by creation date </li>
       <li> 1.1.3.2.8 Users shall be able to sort groups by relevance</li>
</ul>
</details>
<details><summary><b>1.1.3.3 Group Membership</b></summary>
    <ul>
       <li> 1.1.3.3.1 Users shall be able to enter a public group if there is no quota restriction

 </li>
       <li> 1.1.3.3.2 Users shall be able to apply to the groups that requires an application process

 </li>
       <li> 1.1.3.3.3 Users shall be able to provide additional information with their application

 </li>
       <li> 1.1.3.3.4 Users shall be able to leave groups whenever they want
 </li>
       <li> 1.1.3.3.5 Users shall get a notification when they are banned from a group</li>
       <li> 1.1.3.3.5 Users shall get a notification when their application to a private group has been accepted</li>
</ul>
</details>
<details><summary><b>1.1.3.4 Group Moderation</b></summary>
    <ul>
       <li> 1.1.3.4.1 Users shall be granted a moderator role after creating a group</li>
       <li> 1.1.3.4.2 Moderators shall be able to give moderator role to other members</li>
       <li> 1.1.3.4.3 Moderators shall be able to give up their moderator role </li>
       <li> 1.1.3.4.4 Moderators of the private groups shall review applications 
</li>
       <li> 1.1.3.4.5 Moderators of the private groups shall be able to accept applications 
</li>
       <li> 1.1.3.4.6 Moderators of the private groups shall be able to reject applications 
</li>
       <li> 1.1.3.4.7 Moderators shall be able to ban users</li>
       <li> 1.1.3.4.8 Moderators shall be able to view reports created by group members</li>
       <li> 1.1.3.4.9 Moderators shall get a notification when there is a new application to the private group</li>
 </ul>
</details>
 </ul>
</details>

<details><summary> <b>1.1.4 Forum </b> </summary> <blockquote>
<details><summary> <b>1.1.4.1 Forum Posting</b> </summary>
      <ul>
        <li> 1.1.4.1.1 Users shall be able to create new posts within the forum</li>
        <li> 1.1.4.1.2 Users shall be able to select a category for the post</li>
        <li> 1.1.4.1.3 Users shall be able to provide a title for the post</li>
        <li> 1.1.4.1.4 Users shall be able to provide a description for the post</li>
        <li> 1.1.4.1.5 Users shall be able to add tags to their posts</li>
        <li> 1.1.4.1.6 Users shall be able to update their posts</li>
        <li> 1.1.4.1.7 Users shall be able to delete their posts</li>
        <li> 1.1.4.1.8 Users shall be able to vote on posts</li>
        <li> 1.1.4.1.9 Users shall be able to embed images or videos to their posts</li>
     </ul>
</details>
<details><summary> <b>1.1.4.2 Forum Commenting</b> </summary>
     <ul>
        <li> 1.1.4.2.1 Users shall be able to create a comment in a post</li>
        <li> 1.1.4.2.2 Users shall be able to update their comments</li>
        <li> 1.1.4.2.3 Users shall be able to delete their comments</li>
        <li> 1.1.4.2.4 Users shall be able to vote on comments</li>
        <li> 1.1.4.2.5 Users shall be able to embed images or videos to their comments</li>
        <li> 1.1.4.2.6 Users shall be able to reply to comments made by others on a post</li>
</ul>
</details>
<details><summary> <b>1.1.4.3 Forum Search</b> </summary>
     <ul>
        <li> 1.1.4.3.1 Users shall be able to search for specific posts or comments within the forum using keywords or tags</li>
        <li> 1.1.4.3.2 Guest users shall be able to search for specific posts or comments within the forum using keywords or tags</li>
        <li> 1.1.4.3.3 Users shall be able to sort the posts within the forum by their popularity/creation date</li>
        <li> 1.1.4.3.4 Guest users shall be able to sort the posts within the forum by their popularity/creation date</li>
        <li> 1.1.4.3.5 Users shall be able to filter posts based on their creation date</li>
        <li> 1.1.4.3.6 Guest users shall be able to filter posts based on their creation date</li>
        <li> 1.1.4.3.7 Users shall be able to filter posts based on their category and tags</li>
        <li> 1.1.4.3.8 Guest users shall be able to filter posts based on their category and tags</li>
</ul>
</details>
<details><summary> <b>1.1.4.4 Forum Reporting</b> </summary>
     <ul>
        <li> 1.1.4.4.1 Users shall be able to report posts to admins</li>
        <li> 1.1.4.4.2 Users shall be able to report comments to admins</li>
</ul>
</details>
<details><summary> <b>1.1.4.5 Forum Subscription</b> </summary>
     <ul>
        <li> 1.1.4.5.1 Users shall be able to subscribe to a game forum</li>
        <li> 1.1.4.5.2 Users shall be able to see their notifications in their inbox</li>
        <li> 1.1.4.5.3 Users shall receive a notification when a new post is posted in a subscribed forum</li>
        <li> 1.1.4.5.4 Users shall receive a notification when there is a new reply in their posts/comments</li>
</ul>
</details>
<details><summary> <b>1.1.4.6 Forum Moderation</b> </summary>
     <ul>
        <li> 1.1.4.6.1 Forum moderators shall be able to delete posts</li>
        <li> 1.1.4.6.2 Forum moderators shall be able to delete comments</li>
        <li> 1.1.4.6.3 Forum moderators shall be able to ban registered users</li>
        <li> 1.1.4.6.4 Forum moderators shall be able to review reported registered users</li>
        <li> 1.1.4.6.5 Forum moderators shall be able to flag inappropriate content</li>
        <li> 1.1.4.6.6 Forum moderators shall be able to lock posts to prevent further comments</li>
      </ul>
  </details>
</blockquote>
 </details>


<details><summary> <b>1.1.5 Event</b></summary><blockquote>
  <details><summary> <b>1.1.5.1 Event Creation & Details </b> </summary>
    <ul>
       <li> 1.1.5.1.1 Users shall be able to create online/physical events </li>
       <li> 1.1.5.1.2 Users shall add a title and description for their events </li>
       <li> 1.1.5.1.3 Users shall be able to add images to their events </li>
       <li> 1.1.5.1.4 Users shall be able to add tags to their events </li>
       <li> 1.1.5.1.5 Users shall add a participation link and a time  for their online events </li>
       <li> 1.1.5.1.6 Users shall add location details of the event via "geotagging" and time details for their physical events </li>
    </ul>
</details>
  <details><summary> <b>1.1.5.2 User Interactions </b> </summary>
    <ul>
       <li> 1.1.5.2.1 Users shall be able to edit their event details </li>
       <li> 1.1.5.2.2 Users shall be able to delete their event </li>
       <li> 1.1.5.2.3 Users shall be able to join online/physical events </li>
       <li> 1.1.5.2.4 User shall be able see the information about the events </li>
       <li> 1.1.5.2.5 Users shall be able to follow events </li>
       <li> 1.1.5.2.6 Users shall be able to unfollow events </li>
       <li> 1.1.5.2.7 Users shall be able to upvote/downvote the events </li>
       <li> 1.1.5.2.8 Users shall be able to sort the events with respect to some/any criteria </li>
       <li> 1.1.5.2.9 Users should be able to follow/unfollow events with specific tags. </li>
       <li> 1.1.5.2.10 Users shall be able to comment about events </li>
       <li> 1.1.5.2.11 Users shall be able to comment on another comment </li>
       <li> 1.1.5.2.12 Users should be able to add images  to their comments </li>
       <li> 1.1.5.2.13 Users shall be able to edit their comments </li>
       <li> 1.1.5.2.14 Users shall be able to delete their comments </li>
       <li> 1.1.5.2.15 Users shall be able to upvote/downvote other comments </li>
    </ul>
</details>
  <details><summary> <b>1.1.5.3 Reports </b> </summary>
    <ul>
       <li> 1.1.5.3.1 Users shall be able to report an event post</li>
       <li> 1.1.5.3.2 Users shall be able to report a comment made in an event post</li>
    </ul>
</details>
  <details><summary> <b>1.1.5.4 Notifications </b> </summary>
    <ul>
       <li> 1.1.5.4.1 Users shall receive notification about the event he/she follows (notification inbox) </li>
       <li> 1.1.5.4.2 Users shall receive notification when his/her comments get replied by another user (notification inbox) </li>
    </ul>
</details>
</blockquote></details>


<details><summary> <b>1.1.6 Game Review</b> </summary><blockquote>
    <details><summary> <b>1.1.6.1 Reviews</b> </summary><blockquote>
        <ul>
           <li> 1.1.6.1.1 Users shall be able to review the games</li>
           <li> 1.1.6.1.2 Users shall give rating to the games while writing a review</li>
           <li> 1.1.6.1.3 Users shall be able to delete their own reviews</li>
           <li> 1.1.6.1.4 Users should be able to edit their own reviews</li>
           <li> 1.1.6.1.5 Users shall be able to upvote or downvote the reviews</li>
           <li> 1.1.6.1.6 Users shall be able to add tags to their reviews</li>
           <li> 1.1.6.1.7 Users shall be able to remove tags from their reviews</li>
           <li> 1.1.6.1.8 Users shall be able to annotate users in their reviews </li>
        </ul>
    </blockquote></details>
    <details><summary> <b>1.1.6.2 Search</b> </summary><blockquote>
        <ul>
           <li> 1.1.6.2.1 Users shall be able to search reviews by user that wrote the review</li>
           <li> 1.1.6.2.2 Users shall be able to search reviews by the content</li>
        </ul>
    </blockquote></details>
    <details><summary> <b>1.1.6.3 Filter</b> </summary><blockquote>
        <ul>
           <li> 1.1.6.3.1 Users shall be able to filter reviews by their tags</li>
           <li> 1.1.6.3.2 Users should be able to filter reviews by date</li>
           <li> 1.1.6.3.3 Users should be able to filter reviews by upvote ratio</li>
        </ul>
    </blockquote></details>
    <details><summary> <b>1.1.6.4 Sort</b> </summary><blockquote>
        <ul>
           <li> 1.1.6.4.1 Users should be able to sort reviews by date</li>
           <li> 1.1.6.4.2 Users should be able to sort reviews by upvote ratio</li>
        </ul>
    </blockquote></details>
           

</blockquote></details>

<details><summary><b>1.1.7 Promotion</b></summary><blockquote>
    <details><summary><b>1.1.7.1 Forum Promotion</b></summary>
        <ul>
            <li> 1.1.7.1.1 Users should be able to request from admins for their forum entries to be promoted</li>
            <li> 1.1.7.1.2 Users should be able to comment on promoted forum entries and reply to the comments</li>
            <li> 1.1.7.1.3 Users should be able to upvote / downvote promoted forum entries</li>
            <li> 1.1.7.1.4 Users should be able to see if a forum entry is promoted or not</li>
        </ul>
    </details>
    <details><summary><b>1.1.7.2 Game Promotion</b></summary>
        <ul>
            <li> 1.1.7.2.1 Game developers shall be able to request from admins for their game pages to be promoted</li>
            <li> 1.1.7.2.2 Users should be able to see if a game is promoted or not</li>
        </ul>    
    </details>
    <details><summary><b>1.1.7.3 Event Promotion</b></summary>
        <ul>
            <li> 1.1.7.3.1 Event organizors shall be able to request from admins for their event pages to be promoted  </li>
            <li> 1.1.7.3.2 Users should be able to see if an event is promoted or not</li>
        </ul>
    </details>
</blockquote></details>

<details><summary> <b>1.1.8 Games</b></summary><blockquote>
        <ul>
            <li> 1.1.8.1 Users shall be able to filter games by their tags</li>
            <li> 1.1.8.2 Users shall be able to search games by their name</li>
            <li> 1.1.8.3 Users shall request to create a game</li>
            <li> 1.1.8.4 Users shall be able to report games</li>
            <li> 1.1.8.5 Users should be able edit the games that they created</li>
        </ul>
</blockquote></details>


<details><summary> <b>1.1.9 Admins</b> </summary><blockquote>
    <details><summary> <b>1.1.9.1 Forum</b></summary>
        <ul>
            <li> 1.1.9.1.1 Admins shall add forum moderators to a forum</li>
            <li> 1.1.9.1.2 Admins shall have all the authorities forum moderators have</li>
        </ul>
    </details>
    <details><summary> <b>1.1.9.2 Event</b></summary>
        <ul>
            <li> 1.1.9.2.1 Admins shall notify post owners if their event is deleted due to reports and/or rule violations </li>
            <li> 1.1.9.2.2 Admins shall notify comment owners if their comment is deleted due to reports and/or rule violations </li>
            <li> 1.1.9.2.3 Admins shall get a notification after an event is reported </li>
            <li> 1.1.9.2.4 Admins shall get a notification after a comment is reported </li>
            <li> 1.1.9.2.5 Admins shall be able to delete any event (if required) </li>
            <li> 1.1.9.2.6 Admins shall be able to delete any comment (if required) </li>
        </ul>
    </details>
    <details><summary> <b>1.1.9.3 Game Review</b></summary>
        <ul>
            <li> 1.1.9.3.1 Admins shall be able to access reports about the reviews</li>
            <li> 1.1.9.3.2 Admins shall be able to delete all reviews</li>
            <li> 1.1.9.3.3 Admins shall be able to change the tags of the reviews</li>
        </ul>
    </details>
    <details><summary> <b>1.1.9.4 Games</b></summary>
        <ul>
            <li> 1.1.9.4.1 Admins shall be able to add games</li>
            <li> 1.1.9.4.2 Admins shall be able to remove games</li>
            <li> 1.1.9.4.3 Admins shall be able to add tags to a game</li>
            <li> 1.1.9.4.4 Admins shall be able to access reports about the games</li>
            <li> 1.1.9.4.5 Admins shall access the requests to create a game</li>
            <li> 1.1.9.4.6 Admins should be able edit all the games</li>
        </ul>
    </details>
    <details><summary> <b>1.1.9.5 Promotion</b></summary>
        <ul>
            <li> 1.1.9.5.1 Admins shall be able to see promotion requests</li>
            <li> 1.1.9.5.2 Admins shall be able to accept or decline promotion requests</li>
        </ul>
    </details>
    
</blockquote></details>

</blockquote></details>

<details><summary><h3>1.2 System Requirements</h3></summary><blockquote>
<details><summary><b>1.2.1 Annotations</b></summary>
    <ul>
       <li> 1.2.1.1 System shall support users to annotate some context using text or image annotation to clarify any points or to bookmark
       </li>
       <li> 1.2.1.2 System shall support text annotations that include URI that should serve as a hyperlink </li>
       <li> 1.2.1.3 System shall support links to semantic resources that provide detailed information related to the resource </li>
       <li> 1.2.1.4 System shall emphasize annotations via highlighting annotated portion of texts or featuring relevant annotated images
 </li>
    </ul>
</details>

<details><summary><b>1.2.2 Forum</b></summary>
    <ul>
       <li> 1.2.2.1 System shall provide a unique forum for each game </li>
       <li> 1.2.2.2 System shall delete the post and its comments if a registered user deletes his/her post </li>
       <li> 1.2.2.3 System shall ensure that when a thread is deleted, the comments made on that thread are still visible by users </li>
       <li> 1.2.2.4 System shall include moderation tools to allow moderators to manage user-generated content</li>
       <li> 1.2.2.5 System should include a reputation system that allows users to earn points or badges based on their contributions to the                    community </li>
       <li> 1.2.2.6 System shall show the number of upvotes given to a post or a comment in that post or comment</li>
       <li> 1.2.2.7 System should show the number of downvotes given to a post or a comment in that post or comment</li>
    </ul>
</details>
    
    
<details><summary><b>1.2.3 Event</b></summary>
    <ul>
       <li> 1.2.3.1 System shall show the number of upvotes and downvotes given to a event </li>
       <li> 1.2.3.2 System shall show the number of comments that has made to a event </li>
       <li> 1.2.3.3 System shall show the number of upvotes and downvotes given to a comment </li>
       <li> 1.2.3.4 System shall sort comments according to their upvote/downvote ratio </li>
       <li> 1.2.3.5 System shall delete all the comments if the corresponding event is deleted </li>
    </ul>
</details>

<details><summary><b>1.2.4 Group</b></summary>
    <ul>
       <li> 1.2.4.1 System shall keep track of users’ interactions with groups to gather data for the recommendation </li>
       <li> 1.2.4.2 System shall be able to recommend groups based on users interests </li>
       <li> 1.2.4.3 System shall be able to sort groups by their relevance to an user </li>
       <li> 1.2.4.4 System shall make sure that there is no group without a moderator </li>
    </ul>
</details>

<details><summary><b>1.2.5 Promotion</b></summary>
    <ul>
       <li> 1.2.5.1 System shall ensure that promoted forum entries and events will have higher priority in users' homepages regardless of their rating / popularity </li>
       <li> 1.2.5.2 System shall ensure that promoted forum entries will be pinned to top of the related forum page </li>
       <li> 1.2.5.3 System shall ensure that promoted events will be pinned to top of the events page </li> 
       <li> 1.2.5.4 System shall ensure that promoted games will be pinned to top of the games page </li> 
       <li> 1.2.5.5 System shall ensure that after a predefined time, the priority effect will be expired </li>
       <li> 1.2.5.6 System shall send a notification to the user that requested promotion stating whether their request is accepted or not </li>
    </ul>
</details>

<details><summary><b>1.2.6 Recommendations</b></summary>
    <ul>
       <li> 1.2.6.1 System shall track users' activities for recommendation </li>
       <li> 1.2.6.2 System shall recommend an event to the user if there exist a match between categories/topics that user is interested in and tags that event have </li>
       <li> 1.2.6.3 System shall recommend an forum to the user if there exist a match between categories/topics that user is interested in and tags that forum have</li>
       <li> 1.2.6.4 System shall recommend an group to the user if there exist a match between categories/topics that user is interested in and tags that group have</li>
    </ul>
</details>
<details><summary><b>1.2.7 Review </b></summary>
    <ul>
       <li> 1.2.7.1 System shall show a summary about a game </li>
       <li> 1.2.7.2 System shall show the number of upvotes and downvotes given to a game </li>
       <li> 1.2.7.3 System shall delete all the reviews if the corresponding game is deleted. </li>
       <li> 1.2.7.4 System shall show the number of reviews that has made to a game. </li>
       <li> 1.2.7.5 System should direct the user to the owner of the review when the user click on the username of the reviewer </li>
       <li> 1.2.7.6 System should send a notification to the user when s/he is tagged </li>
       <li> 1.2.7.7 System shall not allow guest users to create any reviews </li>
    </ul>
</details>
</blockquote></details>

## Non-Functional Requirements

<details><summary><h3>2.1 Privacy</h3></summary><blockquote>
    <ul>
       <li> 2.1.1 Platform shall follow the rules defined by <a href="https://gdpr.eu/">GDPR</a> and <a href="https://www.kvkk.gov.tr/">KVKK </a></li>
       <li> 2.1.2 Platform shall only register users who accept the Privacy Policy and User agreement </li>
       <li> 2.1.3 Platform shall consider ethical concerns, such as protecting personal information, contact information, adherence to copyrights, and licensing considerations </li>
    </ul>
</blockquote></details>

<details><summary><h3>2.2 Security</h3></summary><blockquote>
    <ul>
       <li> 2.2.1 Platform shall encrypt all sensitive information(including password) prior to storing in database </li>
       <li> 2.2.2 Platform shall generate a <a href="https://jwt.io/">JWT</a> token for every user   </li>
       <li> 2.2.3 Api endpoints shall check <a href="https://jwt.io/">JWT</a> token to authenticate valid users requests     </li> 
       <li> 2.2.4 Platform shall prevent well known attacks like <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">Cross-site scripting</a> or <a href="https://en.wikipedia.org/wiki/SQL_injection">Sql injection</a>      </li> 
       <li> 2.2.5 Platform shall have a SSL certificate </li>
       <li> 2.2.6 Platform shall support HTTPS protocol </li>
    </ul>
</blockquote></details>

<details><summary><h3>2.3 Performance & Reliability</h3></summary><blockquote>
    <ul>
       <li> 2.3.1 Platform shall satisfy at least 1000 user interactions simultaneously </li>
       <li> 2.3.2 Platform shall keep information of at least 10000 users </li>
       <li> 2.3.3 Platform shall respond to a request within at most 2 seconds, excluding the external factors like network delays</li>
       <li> 2.3.4 Platform uptime shall be at least 99%   </li>
    </ul>
</blockquote></details>

<details><summary><h3>2.4 Portability</h3></summary><blockquote>
    <ul>
       <li> 2.4.1 Platform should be accessed via a mobile application </li>
       <li> 2.4.2 Platform should be accessed via web browsers such as Chrome, Firefox, Safari, Edge and Opera </li>
    </ul>
</blockquote></details>

<details><summary><h3>2.5 Accessibility</h3></summary><blockquote>
    <ul>
       <li> 2.5.1 Platform shall support English language   </li>
       <li> 2.5.2 Platform shall support <a href="https://en.wikipedia.org/wiki/UTF-8">UTF-8</a> variable length character encoding   </li>
    </ul>
</blockquote></details>


<details><summary><h3>2.6 Standards</h3></summary><blockquote>
    <ul>
      <li> 2.6.1 Annotations shall comply with the <a href="https://www.w3.org/TR/annotation-model/"> W3C Web Annotation Data Model </a> and follow <a href="https://www.w3.org/standards/"> W3C standards </a> </li>
      <li> 2.6.2 Implementation of geolocation shall be compliant with the guidelines of <a href="https://www.w3.org/wiki/GeoInfo"> W3C GeoInfo  </a></li>
    </ul>
</blockquote></details>