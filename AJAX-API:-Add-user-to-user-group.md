* API endpoint: `/ajax/projects/{project_id}/usergroups/{group_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
group_id  |  integer    |  The unique identifier for a user group.    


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
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to add users to the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted. <br> The user group identified by group_id was not found in the database or is not assigned to the project.

#### Example response

````````````````````````````
{
  "usergroup": {
    "id": 17, 
    "name": "Administrators", 
    "users": [
      {
         "id": 12
         "username": "george", 
         "first_name": "George", 
         "last_name": "Best", 
         "email": "eric@best.uk"
      }, {
        "id": 11,
        "username": "eric", 
        "first_name": "Eric", 
        "last_name": "Cantona", 
        "email": "eric@cantona.fr"
      }
    ]
  }
}
````````````````````````````