* API endpoint: `/ajax/projects/{project_id}/views/{view_id}/usergroups/{group_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
project_id  | integer  |  The unique identifier for a project.    
view_id     | integer  |  The unique identifier for a view.    
group_id    | integer  |  The unique identifier for a user group. 

#### Request body parameters 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
userId      |  integer  |  The unique identifier of the user to be added.  

#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
usergroup   |  Object   |  A [user group object](Response-Object%3A-UserGroup) of the updated user group.

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The user has been added successfully.   
 400  |  The user that is supposed to be added and identified by userId in the request body was not found in the database.    
 401  |  The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to add users to the user group of the view.   
 404  |  The project identified by project_id was not found in the database or has been deleted. <br> The view identified by view_id was not found in the database or is not assigned to the project. <br> The user group identified by group_id was not found in the database or is not assigned to the view.

#### Example respones

````````````````````````````
{
  "usergroup": {
    "id": 363, 
    "name": "User group name",
    "description": "User group description",
    "can_view": true, 
    "can_read": false, 
    "can_admin": false, 
    "can_edit": false, 
    "users": [
      {
        "username": "peter", 
        "first_name": "peter", 
        "last_name": "schmeichel", 
        "email": "peter@schmeichel.dk", 
        "id": 438
      }, 
      {
        "username": "carlos", 
        "first_name": "carlos", 
        "last_name": "valderama", 
        "email": "carlos@valderama.de", 
        "id": 437
      }
    ], 
    "view": {
      "id": 73,
      "name": "Feature type"
    }
  }
}
````````````````````````````