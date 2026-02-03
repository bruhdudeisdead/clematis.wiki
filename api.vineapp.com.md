# Channels
## Featured Channels
`GET /channels/featured`

Do not put your CDN domain into iconUrl/retinaIconUrl. The app will do that.

Response data:

```
{
    "code": "",
    "data": {
        "count": 9,
        "anchorStr": "1408203984",
        "records": [{
            "channelId": 1,
            "channel": "Comedy",
            "iconUrl": "icon.png",
            "retinaIconUrl": "retina-icon.png"
        }, {
            "channelId": 2,
            "channel": "Technology",
            "iconUrl": "icon.png",
            "retinaIconUrl": "retina-icon.png"
        }]
    },
    "previousPage": null,
    "backAnchor": "",
    "anchor": "1408203984",
    "nextPage": null,
    "size": 9,
    "success": true,
    "error": ""
}
```
# Posts
## Create Post
`POST /posts`

Request data:  
**Note:** `thumbnailUrl` is no longer sent in app versions 2.x.x (?) and later.  

* `videoUrl` - The video URL. Provided by the video upload endpoint.
* `thumbnailUrl` - The video thumbnail URL. Provided by the thumbnail upload endpoint.
* `description` - The video description. Provided by the app.
* `entities` - Entities, most of the time only mentions. For tags, you'll need to get them from the video description. `[{'type': 'mention', 'id': <userId>, 'text': <username>, 'range': [start, end]}]`
* `foursquareVenueId` - The foursquare venue ID. Only provided by the app if the user attached a location. This should be used for getting info from the foursquare API and providing information about the location in timelines.
* `venueName` - The foursquare venue name. Only provided by the app if the user attached a location.
* `channelId` - The channel ID. Only provided by the app if the user wants to post to a channel.

Response data:

```
{
    "code": "",
    "data": [],
    "success": true
}
```
## View Post Likes
`GET /posts/(id)/likes`

Response data:

```
{
    "code": "",
    "data": {
        "count": 2,
        "anchorStr": "0",
        "records": [{
                "username": "johndoe",
                "verified": true,
                "vanityUrls": [],
                "avatarUrl": "https://example.com/avatar.jpg",
                "userId": 123,
                "following": 1,
                "profileBackground": "0x33ccbf",
                "user": {
                    "private": 0
                },
                "location": "New York, USA"
            },
            {
                "username": "janedoe",
                "verified": false,
                "vanityUrls": [],
                "avatarUrl": "https://example.com/avatar2.jpg",
                "userId": 456,
                "following": 0,
                "profileBackground": "0x33ccbf",
                "user": {
                    "private": 0
                },
                "location": "Los Angeles, USA"
            }]
    },
    "previousPage": null,
    "backAnchor": "",
    "anchor": "0",
    "nextPage": 2,
    "size": 2,
    "success": true,
    "error": ""
}
```
## Like Post
`POST /posts/(id)/likes`

Response data:

```
{
    "code": "",
    "data": [],
    "success": true
}
```
# Tags
## Search Tags
`GET /tags/search/(query)`

Response data:

```
{
    "code": "",
    "data": {
        "count": 1,
        "records": [
            {
                "tagId": 1,
                "tag": "tag",
            }
        ]
        "previousPage": 1,
        "backAnchor": -1,
        "anchor": 0,
        "nextPage": 2
    }
}
```
# Timelines
## Get Home Timeline
`GET /timelines/graph`

Request data:

* `page` (query parameter)

Response data:

```
{
    "code": "",
    "data": {
        "count": 1,
        "records": [
            {
                "liked": 1,
                "foursquareVenueId": null,
                "userId": 1,
                "private": 0,
                "likes": {
                    "count": 1,
                    "records": [
                        {
                            "username": "bruhdude",
                            "verified": 1,
                            "avatarUrl": "https://media-ivy.a1429.lol/avatars/1763520077404_1_1.3.3.jpg",
                            "created": "2025-11-19T02:50:43.000",
                            "userId": 1,
                            "location": "clematis",
                            "likeId": 1,
                            "user": {
                                "username": "bruhdude",
                                "verified": 1,
                                "description": "It works!",
                                "avatarUrl": "https://media-ivy.a1429.lol/avatars/1763520077404_1_1.3.3.jpg",
                                "userId": 1,
                                "location": "clematis",
                                "explicitContent": null
                            }
                        }
                    ]
                },
                "loops": {
                    "count": 0,
                    "created": "2025-11-19T02:39:13.000",
                    "velocity": 0.1,
                    "onFire": 0
                },
                "thumbnailUrl": "https://media-ivy.a1429.lol/thumbnails/1763519953340_thumbnail.jpg",
                "explicitContent": 0,
                "myRepostId": null,
                "vanityUrls": [],
                "verified": 1,
                "avatarUrl": "https://media-ivy.a1429.lol/avatars/1763520077404_1_1.3.3.jpg",
                "videoUrls": [
                    {
                        "format": "h264",
                        "rate": 30,
                        "videoUrl": "https://media-ivy.a1429.lol/videos/1763519931488_1_1.3.3.mp4"
                    },
                    {
                        "format": "webm",
                        "rate": 30,
                        "videoUrl": "https://media-ivy.a1429.lol/videos/1763519931488_1_1.3.3.mp4"
                    }
                ],
                "comments": {
                    "count": 0,
                    "records": []
                },
                "entities": [],
                "videoLowURL": "https://media-ivy.a1429.lol/videos/1763519931488_1_1.3.3.mp4",
                "videoPreview": "https://media-ivy.a1429.lol/videos/1763519931488_1_1.3.3.mp4",
                "permalinkUrl": "https://example.com/v/7396738795913089024",
                "username": "bruhdude",
                "description": "Keyboard",
                "postId": 7396738795913089000,
                "videoUrl": "https://media-ivy.a1429.lol/videos/1763519931488_1_1.3.3.mp4",
                "created": "2025-11-19T02:39:13.000",
                "shareUrl": "https://example.com/v/7396738795913089024",
                "following": 0,
                "user": {
                    "userId": 1,
                    "avatarUrl": "https://media-ivy.a1429.lol/avatars/1763520077404_1_1.3.3.jpg",
                    "description": "It works!",
                    "location": "clematis",
                    "username": "bruhdude",
                    "verified": 1,
                    "profileBackground": "0x5082e5",
                    "following": 0,
                    "explicitContent": null
                },
                "tags": [],
                "promoted": 0,
                "reposts": {
                    "count": 0,
                    "records": []
                }
            }
        ],
        "previousPage": 1,
        "backAnchor": -1,
        "anchor": 0,
        "nextPage": 2
    },
    "size": 15,
    "success": true,
    "error": ""
}
```
# Users
## Get Notifications
`GET /users/(user id)/notifications`
No matter the user ID, this endpoint should only show the notifications of the authenticated user.  
If there are unread notifications, and the `clear` query parameter is set to `1` (or if the user's app version is 1.x.x), all of them should be marked as read.  
Type IDs:  
* 1 - follow
* 2 - like
* 3 - comment
* 4 - repost
* 5 - follow (again?)
* 6 - moderation action
* 7 - mention
* 8 - mention in comments

Response data:  

```
{
    "code": "",
    "data": {
        "count": 1,
        "records": [
            {
                "body": "<: user | vine://user-id/123 :>johndoe<:> liked your post",
                "userId": 123,
                "thumbnailUrl": "https://example.com/thumbnail.jpg",
                "avatarUrl": "https://example.com/avatar.jpg,
                "username": "johndoe",
                "notificationTypeId": 2,
                "created": "2026-01-01T19:00:00.000000",
                "postId": 133899143138517000,
            }
        ],
        "previousPage": null,
        "anchor": 0,
        "nextPage": null,
        "size": 20
    }
}
```
## Update Profile
`PUT /users/(user id)`

Request data:  
Each value is only sent if the user modified it.  

* `username`
* `description`
* `location`
* `phoneNumber`
* `avatarUrl`

Response data:  

```
{
    "code": "",
    "data": {
        "authoredPostCount": 0,
        "acceptsOutOfNetworkConversations": 0,
        "explicit": 0,
        "postCount": 0,
        "notifyPosts": 0,
        "avatarUrl": "https://example.com/avatar.jpg",
        "shareUrl": "https://example.com/",
        "userId": 123,
        "username": "johndoe",
        "blocked": 0,
        "blocking": 0,
        "loopCount": 0,
        "likeCount": 0,
        "twitterId": null,
        "twitterConnected": false,
        "twitterScreenname": null,
        "twitterVerified": false,
        "hiddenTwitter": 0,
        "followerCount": 0,
        "following": 0,
        "followingCount": 0,
        "description": "",
        "location": "United States",
        "private": 0,
        "repostsEnabled": 1,
        "profileBackground": "0x000000",
        "verified": 1,
        "vanityUrls": [
            "johndoe"
        ]
    },
    "success": true,
    "error": ""
}
```
## Get User Followers
`GET /users/(user id)/followers`

Response data:

```
{
    "code": "",
    "data": {
        "count": 1,
        "anchorStr": "0",
        "records": [{
            "username": "username",
            "verified": 0,
            "vanityUrls": [],
            "avatarUrl": "http://v.cdn.vine.co/v/avatars/xxx",
            "userId": 1234567890,
            "following": 0,
            "profileBackground": "0x33ccbf",
            "user": {
                "private": 0
            },
            "location": "www.username.com"
        }],
        "previousPage": null,
        "anchor": 0,
        "nextPage": null,
        "size": 20
    },
    "success": true,
    "error": ""
}
```
## Get User Following
`GET /users/(user id)/following`

Response data:

```
{
    "code": "",
    "data": {
        "count": 1,
        "anchorStr": "0",
        "records": [{
            "username": "username",
            "verified": 0,
            "vanityUrls": [],
            "avatarUrl": "http://v.cdn.vine.co/v/avatars/xxx",
            "userId": 1234567890,
            "following": 0,
            "profileBackground": "0x33ccbf",
            "user": {
                "private": 0
            },
            "location": "www.username.com"
        }],
        "previousPage": null,
        "anchor": 0,
        "nextPage": null,
        "size": 20
    },
    "success": true,
    "error": ""
}
```
## Follow User
`POST /users/(user id)/followers`

Response data:

```
{
    "code": "",
    "data": [],
    "success": true
}
```
## Unfollow User
`DELETE /users/(user id)/followers`

Response data:

```
{
    "code": "",
    "data": [],
    "success": true
}
```