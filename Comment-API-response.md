#### Response parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
id          | integer   |  A unique identifier for a comment
text        | String    | The comment content.
creator     | Object    | A [[User API response]] representing the creator of the comment
created_at  | Timestamp | The dat and time when the comment has been submitted.
respondsto  | Integer   | The ID of another comment this comment responds to.
responses   | Array     | Array of comments, that respond to this comment.

#### Example

```````
[
    {
        "id": 66,
        "text": "Good food",
        "creator": {
            "id": 422,
            "display_name": "Peter Schmeichel"
        },
        "respondsto" null,
        "created_at": "2014-06-05T11:31:02.613Z",
        "responses": [
            {
                "id": 67,
                "text": "Really? I think the smørrebrød is not authentic",
                "creator": {
                    "id": 423,
                    "display_name": "Brian Laudrup"
                },
                "respondsto" 66,
                "created_at": "2014-06-05T11:31:02.615Z",
                "responses": []
            }
        ]
    },
    {
        "id": 70,
        "text": "You crazy danish folks and your smørrebrød",
        "creator": {
            "id": 426,
            "display_name": "Mehmet Scholl"
        },
        "respondsto" null,
        "created_at": "2014-06-05T11:31:02.622Z",
        "responses": []
    }
]
```````