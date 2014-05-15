* API endpoint: `/api/projects/:project_id/views/:view_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
view_id         | Integer   | A unique identifier for the view.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The view has been returned successfully.
 403  |  The user that has been identified with the request is eligible to access the view.
 404  |  The view identified by the given ID could not be found in the database, has been deleted or has not been assigned to the project.

#### Response

A [[View API response]] object.

````````````````````````````

````````````````````````````