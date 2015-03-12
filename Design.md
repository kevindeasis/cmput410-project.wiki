Based on the requirements we will implement on part 1. Our design will be the following

1. First page is the login page, allow user to login with exist accounts. Also allow user to register as a new author, if the user is not an author, he has no permission to create new post as well as profile.

2. After author successfully login, the home page for now is a list of posts that this user has permission to view. For example, if a user A create a post with visibility of "Private", then other users may not have permission to view this one, in another word, this post will not display as other users login.

3. In the home page, there are links on the tools bar allow user to view/edit own profile, create posts and find user as well as posts

4. Author may follows other Authors, if two authors follow each other, their relations become friends, and for each one of them may view the posts with visibility of "friends" posted by them. If one user A follows another user B, but user B does not follow user A, nothing special happens. In addition, user may send friend request to other user, if he approve your request, those two users become friends.

5. User may edit and delete their own posts, can comment all the posts they could view. But can not modify or delete others posts, unless the admin.

6. User could choose the visibility of their post 'Private','Public','Friend','Friend of Friend','Server only'  