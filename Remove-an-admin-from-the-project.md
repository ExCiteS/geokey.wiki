* API endpoint: `/ajax/projects/:project_id/admins/:user_id/`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters 		

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.
user_id     |  integer  |  The unique identifier for the user to be removed from the group.   


#### Request body parameters 

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 204  |  The user has been removed successfully.   
 403  |  The user that has been signed with the request is not member of the administrators group and therefore not allowed to remove users from the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted. <br> The user group identified by group_id was not found in the database or is not assigned to the project.