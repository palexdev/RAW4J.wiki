<h2 align="center">User API Coverage</h2>  
  
#### Endpoints
  
| Implemented 	|  Type  	| URL                              	| Scopes            	| Notes                                      	|
|:-----------:	|:------:	|----------------------------------	|-------------------	|--------------------------------------------	|
|      ✅      	|  POST  	| `/api/block_user`                	| `account`         	|                                            	|
|      ✅      	|  POST  	| `/api/report_user`               	| `report`          	|                                            	|
|      🔲      	|   GET  	|  `/api/user_data_by_account_ids` 	| `privatemessages` 	|  Not implemented as it seems unnecessary   	|
|      ✅      	|   GET  	| `/api/username_available`        	| `any`             	|                                            	|
|      ✅      	| DELETE 	| `/api/v1/me/friends/username`    	| `subscribe`       	|                                            	|
|      ✅      	|   GET  	| `/api/v1/me/friends/username`    	| `mysubreddits`    	|                                            	|
|      ✅      	|   PUT  	| `/api/v1/me/friends/username`    	| `subscribe`       	|                                            	|
|      ✅      	|   GET  	| `/api/v1/user/username/trophies` 	| `read`            	|                                            	|
|      ✅      	|   GET  	| `/user/username/about`           	| `read`            	|                                            	|
|      ✅      	|   GET  	| `/user/username/overview`        	| `history`         	|                                            	|
|      ✅      	|   GET  	| `/user/username/submitted`       	| `history`         	|        Named POST, in endpoint enum        	|
|      ✅      	|   GET  	| `/user/username/comments`        	| `history`         	|                                            	|
|      ✅      	|   GET  	| `/user/username/upvoted`         	| `history`         	|                                            	|
|      ✅      	|   GET  	| `/user/username/downvoted`       	| `history`         	|                                            	|
|      ✅      	|   GET  	| `/user/username/hidden`          	| `history`         	|                                            	|
|      ✅      	|   GET  	| `/user/username/saved`           	| `history`         	|                                            	|
|      ✅      	|   GET  	| `/user/username/gilded`          	| `history`         	| Seems to return empty Json for some reason 	|
|      ✅      	|   GET  	| `/user/username/gilded/given`    	| `history`         	| Seems to return empty Json for some reason 	|
  
![](https://progress-bar.dev/94/?title=Coverage)  

Notes:
* `[/r/subreddit]` endpoints are not considered user endpoints by RAW4J, they will be implemented in the Subreddit API "section"