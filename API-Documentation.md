API(Subject to change, authentication and data mutation will be added after first project deadline)

Json is not the default, but it will be the defaul after the first project deadline

It uses a different JSON format, but will be restructured after the first project deadline

Below is the API and it returns links to the options you have for using the API WEB: http://cs410.cs.ualberta.ca:41071/service JSON: http://localhost:8900/service/?format=json

Below returns all of the authors in the database WEB: http://cs410.cs.ualberta.ca:41071/service/author JSON: http://cs410.cs.ualberta.ca:41071/service/author?format=json

Below returns a specific authors in the database using their userid WEB: http://cs410.cs.ualberta.ca:41071/service/author/userid JSON: http://cs410.cs.ualberta.ca:41071/service/author/userid/?format=json

Below returns all of the posts in the database WEB: http://cs410.cs.ualberta.ca:41071/service/post/ JSON: http://localhost:8900/service/post/?format=json

Below returns a specific posts in the database using its postid WEB: http://cs410.cs.ualberta.ca:41071/service/post/postid JSON: http://cs410.cs.ualberta.ca:41071/service/post/postid/?format=json

Below returns all of the friend connections in the database WEB: http://cs410.cs.ualberta.ca:41071/service/friends/ JSON: http://cs410.cs.ualberta.ca:41071/service/friends/?format=json

Below returns a specific friend connections in the database WEB: http://cs410.cs.ualberta.ca:41071/service/friends/friendid JSON: http://cs410.cs.ualberta.ca:41071/service/friends/friendid/?format=json

To be implemented: POST and PUT for all models

-----

NOTE: Currently subject to change pending implementation

------
#Distributed Social Networking REST Web Service Interface
------

### Get Posts Available to Author
Send GET to http://service/author/posts

### Get Author Profile
Send GET to http://service/author/userid

### Get Posts from Specific Author
Send GET to http://service/author/{AUTHOR_ID}/posts

### Send Friend Request
Send POST to http://service/friendrequest

### Query Friends of Author
Send POST to http://service/friends/userid

### Friend2friend Querying
Send GET to http://service/friends/userid1/userid2

------
For example JSON content required for API requests, see [https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json)