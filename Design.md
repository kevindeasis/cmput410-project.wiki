Based on the requirements we will implement on part 1 and 2. Our design will be the following

==========Part 1===========


1#. First page is the login page, allow user to login with exist accounts. Also allow user to register as a new author, if the user is not an author, he has no permission to create new post as well as profile. The application for register will be approved by the admin in admin page. Login with be restricted before approved. 

[Login Page](https://github.com/diego04/cmput410-project/blob/master/Documents/login.jpg)

2#. After author successfully login, the home page for now is a list of posts that this user has permission to view. For example, if a user A create a post with visibility of "Private", then other users may not have permission to view this one, in other word, this post will not display as other users login.

[Home Page](https://github.com/diego04/cmput410-project/blob/master/Documents/post.jpg)

3#. In the home page, there are links on the tools bar allow user to view/edit own profile, create posts and find user as well as posts

[Profile Page](https://github.com/diego04/cmput410-project/blob/master/Documents/profile.jpg)

4#. Author may follows other Authors, if two authors follow each other, their relations become friends, and for each one of them may view the posts with visibility of "friends" posted by them. If one user A follows another user B, but user B does not follow user A, nothing special happens. In addition, user may send friend request to other user, if he approve your request, those two users become friends.

4.1# For part two, we change 4, we allow user to view the posts that posted by the user he/she follows. If A follows B, we allow A to view the posted B posted for "Public" "Friends" "FOAF"


[Create Post Page](https://github.com/diego04/cmput410-project/blob/master/Documents/createPost.jpg)


5#. User may edit and delete their own posts, can comment all the posts they could view. But can not modify or delete others posts, unless the admin.

6#. User could choose the visibility of their post 'Private','Public','Friend','Friend of Friend','Server only'  

7#. User are allowed go add friend and add follows, if user A send a friend request to B, after B confirm, they become friend.

[Friend Add Page](https://github.com/diego04/cmput410-project/blob/master/Documents/addFriends.jpg)



==========Part 2===========



8#. We send request with auth of the current user, we will get the posts posted on their server that can be viewed by the current user.

9#. We send request with auth of the current user, get the list of the users on both their and our servers allow the current user to follow or add friend(send friend request)

10#. When click on the posts load from their server, user could see this specific post, in this part, we load this specific post from their server.

11#. When click the author who made the post, user could see the author's profile and the post he made that user can view.

12#. When click "add friend" in user list view page, we will send a friend request to their server, if user there approved, then those two users become friends



==========Part 3===========



13#. After we comment the posts, we will save it locally as well as send this as the put request back to the other groups server, let them know we got new comments.

14#. After we confirm the friend request get from other group, the relation will be saved locally and inform them to load again and update this to their database.

15#. In admin page, input the information about the server host of the other groups(group6 and group3) into Node, after that we could successfully connect to them by using those information

16#. In admin page, if we click off the status on Node, the connection with that group will be disabled, we will stop sharing posts and users with them