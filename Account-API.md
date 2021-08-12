<h2 align="center">Account API Coverage</h2>  
  
#### Endpoints
  
| Implemented |  Type | URL                  | Scopes         |
|:-----------:|:-----:|----------------------|----------------|
|      ✅      |  GET  | `/api/v1/me`         | `identity`     |
|      ✅      |  GET  | `/api/v1/me/karma`   | `mysubreddits` |
|      ✅      |  GET  | `/api/v1/me/prefs`   | `identity`     |
|      ✅      | PATCH | `/api/v1/me/prefs`   | `account`      |
|      ✅      |  GET  | `/api/v1/me/friends` | `read`         |
|      ✅      |  GET  | `/prefs/blocked`     | `read`         |
|      🔲      |  GET  | `/prefs/messaging`   | `read`         |
|      ✅      |  GET  | `/prefs/trusted`     | `read`         |
  
![](https://progress-bar.dev/87/?title=Coverage)  

Notes:
* `/prefs/messaging` is not implemented as it is a legacy endpoint. We don't need it anyway, since the returned JSON file contains two structures, the first containing blocked users and the second containing trusted users. So, no need for that, just use  `/prefs/blocked` and `/prefs/trusted`