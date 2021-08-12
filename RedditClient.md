<h2 align="center">How to obtain an instance of RedditClient</h2>  
  
There are two ways:  
1. Using static method (preferred)  
2. Using the constructor
  
<h3 align="center">Method #1</h3>  

```java
// Example for a Userless Web App
OAuthParameters parameters = new OAuthParameters.AppOnlyFlowBuilder()
        .setUserAgent("The App User-Agent")
        .setClientID("The App Client ID")
        .setClientSecret("The App Client Secret)
        .setPermanent(true|false) // Optional, a permanent access will also give you a refresh token
        .setScopes(A List of Scopes)
        .setLoadAction(A Callable to load an existing OAuthInfo) // Optional
        .setStoreAction(A Consumer to store the existing OAuthInfo) // Optional
        .build(LoginType.USERLESS_WEB);

RedditClient client = RedditClient.login(parameters);
// Null Check before using!!
```
  
<h3 align="center">Method #2</h3>  

```java
// Example for a Installed App with a logged-in user
OAuthParameters parameters = new OAuthParameters.AuthCodeFlowBuilder()
        .setUserAgent("The App User-Agent")
        .setClientID("The App Client ID")
        .setRedirectURI(The page to show after the authorization)
        .setPermanent(true|false) // Optional, a permanent access will also give you a refresh token
        .setScopes(A List of Scopes)
        .setLoadAction(A Callable to load an existing OAuthInfo) // Optional
        .setStoreAction(A Consumer to store the existing OAuthInfo) // Optional
        .build(LoginType.INSTALLED_APP);

OAuthFlow authManager = new OAuthAuthorizationCodeFlow.Builder().from(parameters);

RedditClient client = new RedditClient(authManager).login();
// Null Check before using!!
```
  
Note that Web Apps and Installed Apps have the same parameters except for the Client Secret, which is not given for Installed Apps.  
Scripts are totally different as they need: the username, the password, the Client ID and the Client Secret