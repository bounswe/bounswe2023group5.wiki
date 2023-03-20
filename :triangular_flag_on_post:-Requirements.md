## Glossary
<div>
    <ul>
       <li> <b> Comment: Responses given by registered users to a post.</li>
       <li> <b> Downvote: A type of user feedback that indicates disapproval or dissatisfaction with a particular post or comment.</li>
       <li> <b> Event Organizer: The person or company that created an event page.</li>
       <li> <b> Forum Entry: A page where user posts some content and other users rate and comment on it.</li>
       <li> <b> Forum Page: The page where all forum entries for related game resides.</li>
       <li> <b> Forum: A section of the platform where users can create and participate in discussions about various topics related to gaming.</li>
       <li> <b> Game Developer: The person or company that developed at least one game which is registered on the platform</li>
       <li> <b> Group member: A participant in the group.</li>
       <li> <b> Group moderator: A group member with extra powers that concern group membership and moderation.</li>
       <li> <b> Group tag: A predefined identifier used to categorize groups.</li>
       <li> <b> Group: Voluntary community of users who wish to interact with each other about a common, defined subject.</li>
       <li> <b> Guest user: A user who has not signed up to the system.</li>
       <li> <b> Moderator: A user who is responsible for overseeing and maintaining a specific forum.</li>
       <li> <b> Post: A unit of content that allows users to share their knowledge, opinions, and experiences related to gaming, and to engage with other like-minded individuals in a discussion about their favorite games.</li>
       <li> <b> Private group: A group which can limit people who can join by an application process.</li>
       <li> <b> Promoter: Creator of the promoted forum page</li>
       <li> <b> Promoting: Giving a forum entry more priority</li>
       <li> <b> Public group: A group which anyone who’d like to join can join</li>
       <li> <b> Registered user: A user who has registered to the application and has an account.</li>
       <li> <b> System: The video game review platform.</li>
       <li> <b> Tag: A descriptive keyword or phrase that is added to a post by the user who created it. It is meant to help categorize and organize the post, and make it easier for other users to find it when searching for content related to specific games, genres, or topics.</li>
       <li> <b> Upvote: A type of user feedback that indicates approval or support for a particular post or comment.</li>
       <li> <b> User: A user who has signed up to the system.</li>
       <li> <b> Visitor: A person who has entered the system either as a guest or as an user and is using the system services.</li>
    </ul>
</div>

## Functional Requirements

<details><summary><h3>1.1 User Requirements</h3></summary><blockquote>
<details><summary>1.1.1 Authentication</summary><blockquote>
<details><summary>1.1.1.1 Sign up</summary>
    <ul>
       <li> 1.1.1.1.1 Users shall provide a unique username, email, and a valid password to sign up.
 </li>
       <li> 1.1.1.1.2 Sign up shall be verified via email
 </li>
    </ul>
</details>
<details><summary>1.1.1.2 Login</summary>
    <ul>
       <li> 1.1.1.2.1 Users shall provide their usernames(or email) and passwords to login
 </li>
    </ul>
</details>
<details><summary>1.1.1.3 Sign Out</summary>
    <ul>
       <li> 1.1.1.3.1 Members should be able to sign out from their account.
 </li>
    </ul>
</details>
<details><summary>1.1.1.4 Change Password</summary>
    <ul>
       <li> 1.1.1.4.1 Users should be able to change their passwords.
 </li>
    </ul>
</details>
<details><summary>1.1.1.4 Forgot Password</summary>
    <ul>
       <li> 1.1.1.4.1 Users shall enter their emails to get a password reset link via email
 </li>
        <li> 1.1.1.4.2 Users shall enter their new passwords 
 </li>
    </ul>
</details>
<details><summary>1.1.1.5 Delete Account</summary>
    <ul>
       <li> 1.1.1.5.1 Users should be able to delete their accounts
 </li>
    </ul>
</details>
</blockquote></details>
<details><summary> <b>1.1.2</b> Profile </summary>
  <ul>
       <li> 1.2.2.1 Users shall have a profile page </li>
       <li> 1.2.2.2 Users should be able to edit their profile photos, names, usernames </li>
       <li> 1.2.2.3 Users should be able to list the games they played. They should be able to add and delete games from that list</li>
       <li> 1.2.2.4 Users should be able to put a link of their game store accounts </li>
       <li> 1.2.2.5 Users should be able to see their last activities</li>
       <li> 1.2.2.6 Users should be able to make their profile private or public </li>
       <li> 1.2.2.7 Users should be able to see list their achievements </li>
    </ul>
  </details>

<details><summary>1.1.4 Group</summary><blockquote>
<details><summary>1.1.4.1 Group Creation</summary>
    <ul>
       <li> 1.2.4.1.1 Users should be able to create a group </li>
       <li> 1.2.4.1.2 Users shall add a title to the group </li>
       <li> 1.2.4.1.3 Users shall add a description to the group to convey information like the aim of the group and expectation from members
 </li>
       <li> 1.2.4.1.4 Users should be able to add group tags to the group </li>
       <li> 1.2.4.1.5 Users should be able to choose a game to be associated with the group</li>
       <li> 1.2.4.1.6 Users shall choose the membership policy of the group (private, public)
 </li>
       <li> 1.2.4.1.7 Users should be able to choose a member quota for the group
 </li>
</ul>
</details>
<details><summary>1.1.4.2 Group Finding</summary>
    <ul>
       <li> 1.2.4.2.1 Users shall view a list of groups
 </li>
       <li> 1.2.4.2.2 Users should be able to filter groups by name </li>
       <li> 1.2.4.2.3 Users should be able to filter groups by tag
</li>
       <li> 1.2.4.2.4 Users should be able to filter groups by game
 </li>
       <li> 1.2.4.2.5 Users should be able to filter groups by membership policy

 </li>
       <li> 1.2.4.2.6 Users should be able to sort groups by popularity

 </li>
       <li> 1.2.4.2.7 Users should be able to sort groups by creation date </li>
       <li> 1.2.4.2.8 Users should be able to sort groups by relevance</li>
</ul>
</details>
<details><summary>1.1.4.3 Group Membership</summary>
    <ul>
       <li> 1.2.4.3.1 Users should be able to enter a public group if there is no quota restriction

 </li>
       <li> 1.2.4.3.2 Users should be able to apply to the groups that requires an application process

 </li>
       <li> 1.2.4.3.3 Users should be able to provide additional information with their application

 </li>
       <li> 1.2.4.3.4 Users should be able to leave groups whenever they want
 </li>
</ul>
</details>
<details><summary>1.1.4.4 Group Membership</summary>
    <ul>
       <li> 1.1.4.4.1 Users shall be granted a moderator role after creating a group</li>
       <li> 1.1.4.4.2 Users should be able to give moderator role to other members</li>
       <li> 1.1.4.4.3 Users should be able to give up their moderator role </li>
       <li> 1.1.4.4.4 Moderators of the private groups shall review applications 
</li>
       <li> 1.1.4.4.5 Moderators of the private groups should be able to accept applications 
</li>
       <li> 1.1.4.4.6 Moderators of the private groups should be able to reject applications 
</li>
       <li> 1.1.4.4.7 Moderators should be able to ban users</li>
       <li> 1.1.4.4.8 Moderators should be able to view reports created by group members</li>
 </ul>
</details>
 </ul>
</details>

<details><summary> <b>1.1.2</b> Forum </summary>
      <ul>
        <li> <b>1.1.2.1</b> Registered users shall be able to create new posts within the forum</li>
        <li> <b>1.1.2.2</b> Registered users shall be able to select a category for the post</li>
        <li> <b>1.1.2.3</b> Registered users shall be able to provide a title for the post</li>
        <li> <b>1.1.2.4</b> Registered users shall be able to provide a description for the post</li>
        <li> <b>1.1.2.5</b> Registered users shall be able to add tags to their posts</li>
        <li> <b>1.1.2.6</b> Registered users shall be able to update their posts</li>
        <li> <b>1.1.2.7</b> Registered users shall be able to delete their posts</li>
        <li> <b>1.1.2.8</b> Registered users shall be able to vote on posts</li>
        <li> <b>1.1.2.9</b> Registered users shall be able to embed images or videos to their posts</li>
        <li> <b>1.1.2.10</b> Registered users shall be able to create a comment in a post</li>
        <li> <b>1.1.2.11</b> Registered users shall be able to update their comments</li>
        <li> <b>1.1.2.12</b> Registered users shall be able to delete their comments</li>
        <li> <b>1.1.2.13</b> Registered users shall be able to vote on comments</li>
        <li> <b>1.1.2.14</b> Registered users shall be able to embed images or videos to their comments</li>
        <li> <b>1.1.2.15</b> Registered users shall be able to reply to comments made by others on a post</li>
        <li> <b>1.1.2.16</b> Users shall be able to search for specific posts or comments within the forum using keywords or tags</li>
        <li> <b>1.1.2.17</b> Users shall be able to sort the posts within the forum by their popularity/creation date</li>
        <li> <b>1.1.2.18</b> Users shall be able to filter posts based on their creation date</li>
        <li> <b>1.1.2.19</b> Registered users shall be able to block other users</li>
        <li> <b>1.1.2.20</b> Registered users shall be able to report posts to admins</li>
        <li> <b>1.1.2.21</b> Registered users shall be able to report comments to admins</li>
        <li> <b>1.1.2.22</b> Registered users shall be able to subscribe to a game forum</li>
        <li> <b>1.1.2.23</b> Registered users shall be able to see their notifications in their inbox</li>
        <li> <b>1.1.2.24</b> Registered users shall receive a notification when a new post is posted in a subscribed forum</li>
        <li> <b>1.1.2.25</b> Registered users shall receive a notification when there is a new reply in their posts/comments</li>
        <li> <b>1.1.2.26</b> Moderators shall be able to delete posts</li>
        <li> <b>1.1.2.27</b> Moderators shall be able to delete comments</li>
        <li> <b>1.1.2.28</b> Moderators shall be able to ban registered users</li>
        <li> <b>1.1.2.29</b> Moderators shall be able to review reported registered users</li>
        <li> <b>1.1.2.30</b> Moderators shall be able to flag inappropriate content</li>
        <li> <b>1.1.2.31</b> Moderators shall be able to lock posts to prevent further comments</li>
      </ul>
  </details>


<details><summary> <b>1.1.3</b> Event</summary>
    <ul>
       <li> <b>1.1.3.1</b> Users should be able to create online/physical events </li>
       <li> <b>1.1.3.2</b> Users shall add a title and description for their events </li>
       <li> <b>1.1.3.3</b> Users should be able to add images to their events </li>
       <li> <b>1.1.3.4</b> Users should be able to add tags to their events </li>
       <li> <b>1.1.3.5</b> Users shall add a participation link and a time  for their online events </li>
       <li> <b>1.1.3.6</b> Users shall add location details of the event via "geotagging" and time details for their physical events </li>
       <li> <b>1.1.3.7</b> Users should be able to edit their event details </li>
       <li> <b>1.1.3.8</b> Users should be able to delete their event </li>
       <li> <b>1.1.3.9</b> Users should be able to join online/physical events </li>
       <li> <b>1.1.3.10</b> User shall see the information about the events </li>
       <li> <b>1.1.3.11</b> Users should be able to follow events </li>
       <li> <b>1.1.3.12</b> Users should be able to unfollow events </li>
       <li> <b>1.1.3.13</b> Users should be able to upvote/downvote the events </li>
       <li> <b>1.1.3.14</b> Users should be able to sort the events with respect to some/any criteria </li>
       <li> <b>1.1.3.15</b> Users should be able to follow/unfollow events with specific tags. </li>
       <li> <b>1.1.3.16</b> Users should be able to report an event </li>
       <li> <b>1.1.3.17</b> Users should be able to comment about events </li>
       <li> <b>1.1.3.18</b> Users should be able to comment on another comment </li>
       <li> <b>1.1.3.19</b> Users should be able to add images  to their comments </li>
       <li> <b>1.1.3.20</b> Users should be able to edit their comments </li>
       <li> <b>1.1.3.21</b> Users should be able to delete their comments </li>
       <li> <b>1.1.3.22</b> Users should be able to upvote/downvote other comments </li>
       <li> <b>1.1.3.23</b> Users should be able to report a comment </li>
       <li> <b>1.1.3.24</b> Users shall receive notification about the event he/she follows (notification inbox) </li>
       <li> <b>1.1.3.25</b> Users shall receive notification when his/her comments get replied by another user (notification inbox) </li>
       <li> <b>1.1.3.26</b> Post owners shall receive a notification from admin if their event is deleted </li>
       <li> <b>1.1.3.27</b> Comment owners shall receive a notification from admin if their comment is deleted </li>
       <li> <b>1.1.3.24</b> Admins shall get a notification after an event is reported </li>
       <li> <b>1.1.3.25</b> Admins shall get a notification after a comment is reported </li>
       <li> <b>1.1.3.26</b> Admins shall be able to delete any event (if required) </li>
       <li> <b>1.1.3.27</b> Admins shall be able to delete any comment (if required) </li>
    </ul>
</details>


<details><summary> <b>1.1.5</b> Game Review </summary>
    <ul>
        <li> <b>1.1.5.1</b> Game developers and event organizers shall be able to request from admins for their forum entries to be promoted</li>
        <li> <b>1.1.5.2</b> Users shall be able to review the games</li>
        <li> <b>1.1.5.3</b> Users shall be able to give rating to the games while writing a review</li>
        <li> <b>1.1.5.4</b> Users shall be able to delete their own reviews</li>
        <li> <b>1.1.5.5</b> Users should be able to edit their own reviews</li>
        <li> <b>1.1.5.6</b> Users shall be able to upvote or downvote the reviews</li>
        <li> <b>1.1.5.7</b> Users shall be able to add tags to their reviews</li>
        <li> <b>1.1.5.8</b> Users shall be able to remove tags from their reviews</li>
        <li> <b>1.1.5.9</b> Users shall be able to annotate users in their reviews </li>
        <li> <b>1.1.5.10</b> Users shall be able to search games by their tags</li>
        <li> <b>1.1.5.11</b> Users shall be able to search games by their name</li>
        <li> <b>1.1.5.12</b> Users shall be able to filter reviews by their tags</li>
        <li> <b>1.1.5.13</b> Users should be able to filter reviews by date</li>
        <li> <b>1.1.5.14</b> Users should be able to filter reviews by upvote ratio</li>
        <li> <b>1.1.5.15</b> Users should be able to sort reviews by date</li>
        <li> <b>1.1.5.16</b> Users should be able to sort reviews by upvote ratio</li>
        <li> <b>1.1.5.17</b> Admins shall be able to add games</li>
        <li> <b>1.1.5.18</b> Admins shall be able to remove games</li>
        <li> <b>1.1.5.19</b> Admins shall be able to add tags to a game</li>
        <li> <b>1.1.5.20</b> Admins shall be able to access reports about the games</li>
        <li> <b>1.1.5.21</b> Admins shall be able to access reports about the reviews</li>
        <li> <b>1.1.5.22</b> Admins shall be able to delete all reviews</li>
    </ul>
</details>


<details><summary> <b>1.1.6</b> Promotion</summary>
    <ul>
        <li> <b>1.1.6.1</b> Game developers and event organizers shall be able to request from admins for their forum entries to be promoted</li>
        <li> <b>1.1.6.2</b> Forum entry that is requested to be promoted shall be linked to a corresponding game / event page</li>
        <li> <b>1.1.6.3</b> Forum entry that is requested to be promoted should have content relevant to promotion of corresponding game / event</li>
        <li> <b>1.1.6.4</b> Forum entries that are deemed suitable by admins shall get a Promoted tag</li>
        <li> <b>1.1.6.5</b> Users shall be able to comment on promoted forum entries and reply to comments</li>
        <li> <b>1.1.6.6</b> Users shall be able to upvote or downvote promoted forum entries and their comments</li>
    </ul>
</details>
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
       <li> 1.2.5.1 System shall ensure that promoted forum entries shall have a higher priority in users' homepages regardless of their rating / popularity </li>
       <li> 1.2.5.2 System shall ensure that promoted forum entries shall be pinned to top of the related forum page </li>
       <li> 1.2.5.3 System shall ensure that after a predefined time the priority effect shall be expired </li>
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