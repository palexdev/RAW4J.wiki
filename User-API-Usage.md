<h2 align="center">User API Examples</h2>  
  
(Assuming that you have a RedditClient instance called "client")
  
#### Get info about an user
```java
User user = client.api().userApi().getUser(USERNAME);
```  
  
#### Check if an user exists
```java
boolean exists = client.api().userApi().userExists(USERNAME);
// Or...
boolean exists = client.api().userApi().userExists(An User object);
```