###Author: 
Stores custom data related to users.

| Column | Data Type | Purpose |
| :----- | :-------- | :------ |
| User | user object | links to Django users |
| github_username | char | used for github integration (not implemented) |
| picture | image | profile image for the user |
| approved | boolean | check if user has been approved by an admin |

###Follows: 
Stores information regarding followers.

| Column | Data Type | Purpose |
| :----- | :-------- | :------ |
| Followed | user foreign key | user being followed |
| Follower | user foreign key | user doing the following |

###Friends: 
Stores information regarding friends.

| Column | Data Type | Purpose |
| :----- | :-------- | :------ |
| initiator | user foreign key | sender of friend request |
| receiver | user foreign key | recipient of friend request |
| approvedrequest | boolean | has the friend request been accepted |

###Posts: 
Stores post data. 

| Column | Data Type | Purpose |
| :----- | :-------- | :------ |
| post_id | unique ID | post ID number |
| post_author | author foreign key | links to author of the post |
| post_title | char | title of the post |
| post_text | char | post contents |
| visiblity | char | post visiblity settings: PRIVATE, PUBLIC, FRIENDS, FOAF |
| image | image | image uploaded with the post |