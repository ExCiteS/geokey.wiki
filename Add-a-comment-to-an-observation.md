#### API endpoints

Depending on your role within the project, there are different endpoints for getting a single observation. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/observations/:observation_id/comments/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission Denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/mycontributions/:observation_id/comments/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/views/:view_id/:observation_id/comments/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
view_id         | Integer   | Optional. The unique identifier for the view.
observation_id  | Integer   | Optional. The unique identifier for the observation.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The comments have been returned successfully.
 403  |  The observation is not accessible through this endpoint. See above for details. 
 404  |  The project identified by the given ID could not be found in the database. <br> The view identified by the given ID could not be found in the database. <br> The observation identified by the given ID could not be found in the database.

#### Response

An array [[Comment API response]] objects.

#### Example

````````````````````````````

````````````````````````````