#### API endpoints

Depending on your role within the project, there are different endpoints to a comment to an observation. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/maps/all-contributions/contributions/:observation_id/comments/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission Denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/maps/my-contributions/contributions/:observation_id/comments/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/maps/:maps_id/contributions/:observation_id/comments/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
map_id         | Integer   | Optional. The unique identifier for the map.
observation_id  | Integer   | The unique identifier for the observation.

#### Request body parameters

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
text            | String    | The content of the comment
respondsto      | Integer   | The ID of a comment this comment responds to.

```
{
    "text": "Really? I think the smørrebrød is not authentic."
    "respondsto": 66
}
```

#### Response codes

Code  |  Reason
------|-----------------------------------------
 201  |  The comment has been created successfully.
 400  |  The comment you try to respond to is not a comment to this observation.
 403  |  The observation is not accessible through this endpoint. See above for details. 
 404  |  The project identified by the given ID could not be found in the database. <br> The view identified by the given ID could not be found in the database. <br> The observation identified by the given ID could not be found in the database or has not been contributed by the user signed with the request.

#### Response

An array [[Comment API response]] objects.

#### Example

````````````````````````````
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
````````````````````````````