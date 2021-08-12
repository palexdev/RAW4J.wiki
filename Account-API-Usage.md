<h2 align="center">Account APIs Examples</h2>  
  
(Assuming that you have a RedditClient instance called "client")
  
#### Get info about the logged user
```java
User loggedUser = client.api().accountApi().getLoggedUser();
```  

Note that subsequent calls to the same method will always return the same object as it is stored in memory,
if you need to update its data you need to call:
```java
User loggedUser = client.api().accountApi().refreshLoggedUser().getLoggedUser();
```  

There's also an alternative way:  
```java
User loggedUser = client.api().accountApi().getMe(); (the first one is preferred though)
```  
  
#### Get the list of your preferences  
```java
Prefs prefs = client.api().accountApi().getPrefs();
```  
  
#### Update your preferences
```java
Prefs newPrefs = client.api().accountApi().updatePrefs() // This will return an instance of PrefsUpdater
        .setPref1(...)
        .setPref2(...)
        .setPref3(...)
        .patch(); // This will return a new instance of Prefs with the updated ones

/*
Note that if you retrieved your Prefs before you have two options:
- Replace the old instance with the new one
- Update the old one using prefs.update(newPrefs)
*/
```  
  
#### Get a summary of your karma per subreddit
```java
KarmaList karmaList = client.api().accountApi().getKarmaList();
```  
  
#### Get list of your trophies
```java
TrophyList trophyList = client.api().accountApi().getTrophyList();
```  
  
#### Get friends, blocked and trusted users
```java
UserList friends = client.api().userListRequestBuilder() // This will return an instance of UserListRequestBuilder
        .get(UserListType.FRIENDS) // This will return a new instance of UserList containing your friends

UserList blocked = client.api().userListRequestBuilder() // This will return an instance of UserListRequestBuilder
        .get(UserListType.BLOCKED) // This will return a new instance of UserList containing blocked users

UserList trusted = client.api().userListRequestBuilder() // This will return an instance of UserListRequestBuilder
        .get(UserListType.TRUSTED) // This will return a new instance of UserList containing trusted users

/*
Note the UserList are navigable. This means that if you have a lot of friends for example,
they won't be all listed in the first UserList
object, so in order to "go to the next page" you have to...
*/
UserList prevRetrievedFriends = ...;

/*
You actually have two options and this is important so READ THIS CAREFULLY!
The UserListRequestBuilder makes use of a cache system so that the navigation is smoother.
Also note that the cache system allows you to specify a fallback action to perform in case of cache miss,
you can also enable and disable the action with a boolean.
Every time you call its next and previous methods if first checks if the item is already present in the cache,
in case it is not, the resulting action depends on which method you have called.
There are two methods for each (two next, two previous), two have no arguments and the other two
take a UserList as an argument.
Before explaining the no-arg ones I need to talk about the concept of "current".
When the builder executes a request to the server it sets the "current" property of the cache to the retrieved item,
so the current is always the last fetched item.
No-arg methods check if the current is not null and try to navigate from it, in case it is null or has no next, it
relies on the fallback action specified (if it's enabled).
Methods with argument navigate from the passed UserList object, in case of fail (next is null),
relies on the fallback action specified if it's enabled, otherwise sends a get request to the server.
Let's see the example...
*/
UserList nextFriends = client.api().userListRequestBuilder().next();
/*
As explained above, this works using the last fetched item,
if you previously sent another request this won't give you
the next friends page!!!
*/
UserList nextFriends = client.api().userListRequestBuilder().next(prevRetrievedFriends);
/*
As explained above, this is the parameterized method, it retrieves
the next friends page from the previous retrieved (if searched in cache anyway before
sending a get request)
*/

// The same examples above apply to "previous" methods as well
```  