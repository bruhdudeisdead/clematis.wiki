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
# Users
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