#### API endpoints

Depending on your role within the project, there are different endpoints for getting all comments of an observation. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/maps/all-contributions/contributions/:contribution_id/comments/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission Denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/maps/my-contributions/contributions/:contribution_id/comments/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/maps/:map_id/contributions/:contribution_id/comments/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
map _id         | Integer   | Optional. The unique identifier for the map.
contribution_id | Integer   | The unique identifier for the contribution.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The comments have been returned successfully.
 403  |  The observation is not accessible through this endpoint. See above for details. 
 404  |  The project identified by the given ID could not be found in the database. <br> The map identified by the given ID could not be found in the database. <br> The contribution identified by the given ID could not be found in the database or has not been contributed by the user signed with the request.

#### Response

An array [[Comment API response]] objects.

#### Example

````````````````````````````
[
    {
        "id": 66,
        "text": "Good food",
        "creator": {
            "id": 422,
            "display_name": "Peter Schmeichel"
        },
        "respondsto": null,
        "created_at": "2014-06-05T11:31:02.613Z",
        "responses": [
            {
                "id": 67,
                "text": "Really? I think the smørrebrød is not authentic",
                "creator": {
                    "id": 423,
                    "display_name": "Brian Laudrup"
                },
                "respondsto": 66,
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
        "respondsto": null,
        "created_at": "2014-06-05T11:31:02.622Z",
        "responses": []
    }
]
````````````````````````````