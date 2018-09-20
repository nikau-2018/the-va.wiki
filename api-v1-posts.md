# GET ROUTES

## GET array of all posts
##### GET /api/v1/posts
##### GET http://localhost:3001/api/v1/posts

```
{
    "posts": [
        {
            "id": 2000,
            "userId": 1000,
            "displayName": "Curious Capybara",
            "title": "CC Post 1",
            "body": "CC Post 1 Body Content",
            "upvotes": 0,
            "downvotes": 0,
            "reported": 0,
            "createdAt": 1537414348908,
            "updatedAt": null
        },
        {
            "id": 2001,
            "userId": 1001,
            "displayName": "Wobbly Wombat",
            "title": "WW Post 1",
            "body": "WW Post 1 Body Content",
            "upvotes": 0,
            "downvotes": 0,
            "reported": 0,
            "createdAt": 1537414348908,
            "updatedAt": null
        },
        {
            "id": 2002,
            "userId": 1001,
            "displayName": "Wobbly Wombat",
            "title": "WW Post 2",
            "body": "WW Post 2 Body Content",
            "upvotes": 0,
            "downvotes": 0,
            "reported": 0,
            "createdAt": 1537414348908,
            "updatedAt": null
        }
    ]
}
```

***

## GET array of replies for a given postId
##### GET /api/v1/posts/:postId
##### GET http://localhost:3001/api/v1/posts/2002

```
{
    "replies": [
        {
            "id": 2,
            "postId": 2002,
            "userId": 1000,
            "displayName": "CC",
            "text": "CC Reply to WW1 ",
            "upvotes": 0,
            "downvotes": 0,
            "reported": 0,
            "createdAt": 1537414348914,
            "updatedAt": null
        },
        {
            "id": 3,
            "postId": 2002,
            "userId": 1001,
            "displayName": "Wobbly Wombat",
            "text": "WW Own reply to WW1",
            "upvotes": 0,
            "downvotes": 0,
            "reported": 0,
            "createdAt": 1537414348914,
            "updatedAt": null
        }
    ]
}
```

***

# POST ROUTES