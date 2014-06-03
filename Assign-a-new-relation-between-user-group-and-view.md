* API endpoint: `/ajax/projects/:project_id/usergroups/:group_id/views/`
* HTTP method: `POST`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
group_id    |  integer  |  The unique identifier for a user group.    


#### Request body parameters 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
view      |  integer  |  The unique identifier of the view to be added.   


#### Response codes

Code  |  Reason
------|-----------------------------------------
 201  |  The view has been added successfully.   
 400  |  The view that is supposed to be added and identified by userId in the request body was not found in the database.    
 403  |  The view that has been signed with the request is not member of the administrators group and therefore not allowed to add views to the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted. <br> The user group identified by group_id was not found in the database or is not assigned to the project.

#### Response

A [[View UserGroup relation API Response]] object.

````````````````````````````
{
  "id": 17, 
  "can_read": true,
  "can_view": true,
  "can_moderate": false
}
````````````````````````````