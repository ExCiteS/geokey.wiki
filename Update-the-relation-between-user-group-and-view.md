* API endpoint: `/ajax/projects/:project_id/usergroups/:group_id/views/:view_id/`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
group_id    |  integer  |  The unique identifier for a user group.    
view_id     |  integer  |  The unique identifier for a view.    


#### Request body parameters

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged. 

Parameter    | Type      | Description
-------------|-----------|--------------------------------------
description  |  String   | The detailed description of the nature of the project.
can_view     |  Boolean  | Indicates if users of the group can view data in the view. 
can_read     |  Boolean  | Indicates if users of the group can read data in the view. 
can_moderate |  Boolean  | Indicates if users of the group can moderate data in the view. 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The relation has been updated successfully.   
 403  |  The user that has been signed with the request is not member of the administrators group and therefore not allowed to update the relation.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted. <br>
The user group is not assigned to the project or does not exist in the data base.<br>
The view has no relation with the user group or is not assigned to the project or does not exist in the data base.

#### Response:

A [[View UserGroup relation API Response]] object.

````````````````````````````
{
  "id": 17, 
  "can_read": true,
  "can_view": true,
  "can_moderate": false
}
````````````````````````````

