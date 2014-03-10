* API endpoint: `/ajax/projects/{project_id}/views/{view_id}/usergroups/{group_id}/users/{user_id}`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters 		

Parameter   | Type     | Description
------------|----------|--------------------------------------
project_id  | integer  | The unique identifier for a project.
view_id     | integer  | The unique identifier for a view.
group_id    | integer  | The unique identifier for a user group.
user_id     | integer  | The unique identifier for the user to be removed from the group.   


#### Request body parameters 

N/A

#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
success     | String    | Success message

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The user has been removed successfully.   
 401  |  The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to remove users from the user group of theview.   
 404  |  The project identified by project_id was not found in the database or has been deleted.<br>The view identified by view_id was not found in the database or has been deleted.<br>The user group identified by group_id was not found in the database or is not assigned to the project.<br>The user identified by user_id was not found in the database or is not member of the group. 

#### Example response:

````````````````````````````
{
  "success": "The user has been successfully removed from the group."
}
````````````````````````````