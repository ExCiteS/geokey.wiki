* API endpoint: `/ajax/projects/:project_id/usergroups/:group_id/views/:view_id/`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
group_id    |  integer  |  The unique identifier for a user group.    
view_id     |  integer  |  The unique identifier for a view.    


#### Request body parameters

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 204  |  The relation has been dleted successfully.   
 403  |  The user that has been signed with the request is not member of the administrators group and therefore not allowed to delete the relation.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted. <br>
The user group is not assigned to the project or does not exist in the data base.<br>
The view has no relation with the user group or is not assigned to the project or does not exist in the data base.

#### Response:

N/A
