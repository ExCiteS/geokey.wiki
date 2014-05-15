* API endpoint: `/api/projects/:project_id/observations/:observation_id/`
* HTTP method: `DELETE`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
observation_id  | Integer   | A unique identifier for the observation.

#### Request body parameters

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 204  | The observation has been deleted successfully.
 403  | The user signed with request is not allowed to contribute to the project. 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.