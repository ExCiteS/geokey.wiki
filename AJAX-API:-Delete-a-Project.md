* API endpoint: `/ajax/projects/{project_id}`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for the project.    


#### Request body parameters

N/A

#### Response fields

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The project has been deleted successfully.   
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to delete the project.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.  