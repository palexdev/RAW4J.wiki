<h2 align="center">User API Examples</h2>  
  
(Assuming that you have a RedditClient instance called "client")
  
#### Add a friend
```java
ListingUser friend = client.userApi().addFriend(USERNAME);
```  
  
#### Remove a friend
```java
client.userApi().removeFriend(USERNAME);
```  
  
#### Block a user
```java
client.userApi().blockUser(USERNAME);
```  
  
#### Unblock a user
```java
client.userApi().unblockUser(USERNAME);
```  
  
#### Get the trophies list of a user
```java
TrophyList trophies = client.userApi().getTrophies(USERNAME);
```  
  
#### Get info about a user
```java
User user = client.userApi().getUser(USERNAME);
```  
  
#### Report a user
```java
client.userApi().reportUser(USERNAME, THE_REASON);
// or...
client.userApi().reportUser(USERNAME, THE_REASON, JSON_DATA); // It's not documented what the json data is, just extra details
```  
  
#### Check if a user exists
```java
boolean exists = client.userApi().userExists(USERNAME);
```  
  
#### Check if a username is available
```java
boolean available = client.userApi().usernameAvailable(USERNAME);
```  
  
## Request Builders and Iterators  
The User API offers three remaining APIs to get Comments, Overviews and Posts listings.  
Listings are managed by so-called "Request Builders" that can fetch a listing and get their next/previous "page".  
I won't explain too much here, as everything is documented in the Javadoc.  
  
#### Get a user's comments
```java
// 1st way
CommentListRequestBuilder builder = client.userApi().commentListRequestBuilder(USERNAME);
CommentList first = builder.get(); // Retrieves the first listing
CommentList next = builder.next(first); // Retrieves the next listing
CommentList previous = builder.previous(next); // Retrieves the previous listing, in this example will be equal to "first"
// Keep in mind that if there's no next or previous the builder will return `null`

// 2nd way
List<CommentList> allComments = new ArrayList();
CommentListRequestBuilder builder = client.userApi().commentListRequestBuilder(USERNAME);
builder.forEach(allComments::add);

// 3rd way
List<CommentList> allComments = new ArrayList();
ListingIterator<CommentList> iterator = redditClient.userApi().commentListIterator(USERNAME);
while (iterator.hasNext()) {
    CommentList cl = iterator.next();
    allComments.add(cl);
}

// 4th way
List<CommentList> allComments = ListingStreamSupport.asStream(client.userApi().commentListIterator(USERNAME))
    .collect(Collectors.toList());

/*
Note that those examples collect instances of CommentList, to get the comments you must call the `comments()` method of CommentList.
You can also use Java Streams to map CommentLists to Comments of course.
*/

```  
  
#### Get a user's posts  
Little note before seeing the examples TYPE means that the builder can manage multiple endpoints that return the same
data structure, check the Javadoc, it's all documented there.  
  
```java
// 1st way
PostListRequestBuilder builder = client.userApi().postListRequestBuilder(TYPE, USERNAME);
PostList first = builder.get(); // Retrieves the first listing
PostList next = builder.next(first); // Retrieves the next listing
PostList previous = builder.previous(next); // Retrieves the previous listing, in this example will be equal to "first"
// Keep in mind that if there's no next or previous the builder will return `null`

// 2nd way
List<PostList> allPosts = new ArrayList();
PostListRequestBuilder builder = client.userApi().postListRequestBuilder(TYPE, USERNAME);
builder.forEach(allPosts::add);

// 3rd way
List<PostList> allPosts = new ArrayList();
ListingIterator<PostList> iterator = redditClient.userApi().postListIterator(TYPE, USERNAME);
while (iterator.hasNext()) {
    PostList pl = iterator.next();
    allPosts.add(pl);
}

// 4th way
List<PostList> allPosts = ListingStreamSupport.asStream(client.userApi().postListIterator(TYPE, USERNAME))
    .collect(Collectors.toList());

/*
Note that those examples collect instances of PostList, to get the posts you must call the `posts()` method of PostList.
You can also use Java Streams to map PostLists to Posts of course.
*/

```  
  
#### Get a user's overview  
Little note before seeing the examples TYPE means that the builder can manage multiple endpoints that return the same
data structure, check the Javadoc, it's all documented there.  
  
```java
// 1st way
OverviewRequestBuilder builder = client.userApi().overviewRequestBuilder(TYPE, USERNAME);
Overview first = builder.get(); // Retrieves the first listing
Overview next = builder.next(first); // Retrieves the next listing
Overview previous = builder.previous(next); // Retrieves the previous listing, in this example will be equal to "first"
// Keep in mind that if there's no next or previous the builder will return `null`

// 2nd way
List<Overview> overviews = new ArrayList();
OverviewRequestBuilder builder = client.userApi().overviewRequestBuilder(TYPE, USERNAME);
builder.forEach(overviews::add);

// 3rd way
List<Overview> overviews = new ArrayList();
ListingIterator<Overview> iterator = redditClient.userApi().overviewIterator(TYPE, USERNAME);
while (iterator.hasNext()) {
    Overview ow = iterator.next();
    overviews.add(ow);
}

// 4th way
List<Overview> overviews = ListingStreamSupport.asStream(client.userApi().overviewIterator(TYPE, USERNAME))
    .collect(Collectors.toList());

/*
Overview is a particular data structure because it contains both posts and comments of a user.
Because of this Overview offers three methods:
    - `comments()` to get the comments
    - `posts()` to get the posts
    - `submissions()` to get all posts and comments

Note that `submissions()` returns a List of Submission (List<Submission>), which is the base class of Comment and Post
*/

```  
  