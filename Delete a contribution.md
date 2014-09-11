#### API endpoints

Depending on your role within the project, there are different endpoints for getting a single observation. 

##### All users who have access to the project

* API endpoint: `/api/projects/:project_id/data-groupings/all-contributions/contributions/:contribution_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

##### Project Contributors

* API endpoint: `/api/projects/:project_id/maps/data-groupings/contributions/:contribution_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to data groupings

* API endpoint: `/api/projects/:project_id/data-groupings/:grouping/contributions/:contribution_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that data grouping.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
grouping_id      | Integer   | Optional. The unique identifier for the view.
contribution_id  | Integer   | The unique identifier for the contribution.

#### Request body parameters

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 204  | The observation has been deleted successfully.
 403  | The user signed with request is not allowed to delete the observation (refer to [API endpoints](#api-endpoints) for clearification). 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.