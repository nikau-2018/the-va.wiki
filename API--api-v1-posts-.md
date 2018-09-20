# GET ROUTES

## GET array of replies for a given postId
##### /api/v1/posts/:postId
##### localhost:3001/api/v1/posts/2002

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
