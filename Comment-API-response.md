#### Response parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
id          | integer   |  A unique identifier for a comment
text        |           |
creator     |           |
created_at  |           |
respondsto  |           |
responses   |           |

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
        "created_at": "2014-06-05T11:31:02.613Z",
        "responses": [
            {
                "id": 67,
                "text": "Really? I think the smørrebrød is not authentic",
                "creator": {
                    "id": 423,
                    "display_name": "Brian Laudrup"
                },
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
        "created_at": "2014-06-05T11:31:02.622Z",
        "responses": []
    }
]
```````