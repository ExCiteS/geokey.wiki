#### API endpoints

Depending on your role within the project, there are different endpoints for deleting an observation. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/maps/all-contributions/:contribution_id/`
* HTTP method: `DELETE`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/maps/my-contributions/:contribution_id/`
* HTTP method: `DELETE`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/maps/:maps_id/:contribution_id/`
* HTTP method: `DELETE`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
map_id         | Integer   | **Optional.** A unique identifier for the map.
contribution_id | Integer   | A unique identifier for the observation.

#### Request body parameters

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 204  | The observation has been deleted successfully.
 403  | The user signed with request is not allowed to delete the observation (refer to [API endpoints](#api-endpoints) for clearification). 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.