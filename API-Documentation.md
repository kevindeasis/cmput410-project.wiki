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