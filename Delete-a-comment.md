#### API endpoints

Depending on your role within the project, there are different endpoints for deleting a single comment. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/maps/all-contributions/contributions/:contribution_id/comments/:comment_id/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission Denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/maps/my-contributions/contributions/:contribution_id/comments/:comment_id/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/maps/:maps_id/contributions/:contribution_id/comments/:comment_id/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
map _id         | Integer   | Optional. The unique identifier for the view.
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