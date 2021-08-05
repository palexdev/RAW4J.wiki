<h2 align="center">OAuth Types</h2>
  
As of now, RAW4J offers three types of OAuth Flow:  
1. [Userless Flow (aka App Only Auth Flow)](#userlessflow)
2. [Authentication Code Flow](#codeflow)
2. [Script Auth Flow](#scriptflow)  
  
<a name="userlessflow"></a>  
<h3 align="center">Userless Flow (OAuthAppOnlyFlow class)</h3>
  
This flow is suitable for accessing Reddit API without the authorization from a user. For example, to explore Reddit without logging in.  
A post request is made to `https://www.reddit.com/api/v1/access_token` with two parameters (part of POST data not URL):  
| Parameter  	| Value                                            	|
|------------	|--------------------------------------------------	|
| grant_type 	| `https://oauth.reddit.com/grants/installed_client` 	|
| device_id  	| 20-30 character ASCII string                     	|
  
Optionally as a URL parameter you can add this: `?duration=permanent` to also get a refresh token. By default, Reddit gives temporary tokens (so no refresh token sent). RAW4J instead asks for a permanent token by default.  
The response will be something like this:  
```
{
    "access_token": Your access token,
    "token_type": "bearer",
    "expires_in": Unix Epoch Seconds,
    "scope": A scope string,
    "refresh_token": A refresh token (present only if `?duration=permanent` was specified)
}
```
  
To generate the `device_id` RAW4J uses `UUID.randomUUID()`
  
<a name="codeflow"></a>  
<h3 align="center">Authorization Code Flow (OAuthAuthorizationCodeFlow class)</h3>
  
This flow is suitable for accessing Reddit API with a logged-in user. To let your app access Reddit API and user information, the user must first allow the app to do so.  
The authorization process starts with the user being redirected to the browser, this page is shown:  
![](https://camo.githubusercontent.com/71b93597ee8af39ee5533634416c28ed42089b8fe40ca29a59435fea7abd75a5/687474703a2f2f692e696d6775722e636f6d2f3175666845774e2e706e67)  
The user can either authorize the app or deny the access, the server will handle the response and check if the access was granted or not. In the latter, the `RedditClient` instance will be `null`.
  
How does it work. So, like I just said the user is redirected to the browser, to be precise at this page:  
```
https://www.reddit.com/api/v1/authorize?client_id=CLIENT_ID&response_type=TYPE&
state=RANDOM_STRING&redirect_uri=URI&duration=DURATION&scope=SCOPE_STRING
```
  
The parameters are:  
| Parameter     	| Value                                                            	|
|---------------	|------------------------------------------------------------------	|
| client_id     	| The Client ID generated during app registration                  	|
| response_type 	| `code`                                                           	|
| state         	| In RAW4J a random generated alphanumeric string of 10 characters 	|
| redirect_uri  	| The redirect_uri you have specified during registration          	|
| duration      	| Either `temporary` or `permanent`                                	|
| scope         	| A list of scopes. RAW4J handles it with an enum                  	|
  
The request returns a `code` which can be used to retrieve an access token by sending a POST request here `https://www.reddit.com/api/v1/access_token` with the following parameters (part of POST data not URL):  
| Parameter    	| Value                                                   	|
|--------------	|---------------------------------------------------------	|
| grant_type   	| `authorization_code`                                      	|
| code         	| The previously retrieved code                           	|
| redirect_uri 	| The redirect_uri you have specified during registration 	|
  
This header must be specified too:  
| Header        	| Value                                                                                                                                                                                                               	|
|---------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Authorization 	| HTTP Basic Auth.<br>The username is the `Client ID` of the app.<br>The password is the `Client Secret` of the app.<br>In case of Installed Apps (which do not have the `Client Secret`) <br>the field remains blank 	|
  
The response will be something like this:  
```
{
    "access_token": Your access token,
    "token_type": "bearer",
    "expires_in": Unix Epoch Seconds,
    "scope": A scope string,
    "refresh_token": A refresh token (present only if `?duration=permanent` was specified)
}
```
  
And that's why it's called Code Flow: ```Authorize the App -> Retrieve the code -> Retrieve the access token```  
  
<a name="scriptflow"></a>  
<h3 align="center">Script Auth Flow (OAuthScriptFlow class)</h3>
  
This flow is suitable for bots, for example. This will only work for script type apps, which will ONLY have access to accounts registered as "developers" of the app and require the application to know the user's password.
  
Since this is a direct access (username and password) it's the easiest one to implement.  
A POST request to `https://www.reddit.com/api/v1/access_token` with the following parameters (part of POST data not URL):  
| Parameter  	| Value               	|
|------------	|---------------------	|
| grant_type 	| `password`          	|
| username   	| The Reddit username 	|
| password   	| The Reddit password 	|
  
This header must be specified too:  
| Header        	| Value                                                                                                              	|
|---------------	|--------------------------------------------------------------------------------------------------------------------	|
| Authorization 	| HTTP Basic Auth.<br>The username is the `Client ID` of the app.<br>The password is the `Client Secret` of the app. 	|
  
As far as I know, to refresh the token you just acquire a new one, for scripts no `refresh_token` is sent.
  
  
### This is common to all flows
This is not well documented. It's written somewhere for sure, but it's hard to find. You must also include this header, as far as I know for all flows: 
| Header     	| Value                                                                                                                                                                                                                              	|
|------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| User-Agent 	| A string that identifies the App.<br>Typically, it includes: the target platform, the version of the app<br>and the Reddit username of the developer. [Example and Rules](https://github.com/reddit-archive/reddit/wiki/API#rules) 	|