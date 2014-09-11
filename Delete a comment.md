#### API endpoints

Depending on your role within the project, there are different endpoints for getting all comments of an observation. 

##### All users

* API endpoint: `/api/projects/:project_id/data-groupings/all-contributions/contributions/:contribution_id/comments/:comment_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

##### Project Contributors

* API endpoint: `/api/projects/:project_id/data-groupings/my-contributions/contributions/:contribution_id/comments/:comment_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to data groupings

* API endpoint: `/api/projects/:project_id/data-groupings/:category_id/contributions/:contribution_id/comments/:comment_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that data grouping and are permitted to edit data.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
category_id         | Integer   | Optional. The unique identifier for the view.
contribution_id  | Integer   | The unique identifier for the observation.

#### Request body parameters

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 204  |  The comment has been deleted successfully.
 403  |  The observation is not accessible through this endpoint. See above for details. 
 404  |  The project identified by the given ID could not be found in the database. <br> The view identified by the given ID could not be found in the database. <br> The contribution identified by the given ID could not be found in the database or has not been contributed by the user signed with the request.

#### Response

N/A