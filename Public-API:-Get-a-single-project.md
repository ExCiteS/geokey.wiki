* API endpoint: `/api/projects/{project_id}`
* HTTP method: `GET`
* Authorisation: Required

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
`project_id`    | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 
 
#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project     | Object    | The requested [project](Response-Object%3A-Project). 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The list of projects has been returned successfully.
 401  |  The project is not public and the user that has been identified with the request is not member of the administrators or contributors group and therefore not allowed to access the project.
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.