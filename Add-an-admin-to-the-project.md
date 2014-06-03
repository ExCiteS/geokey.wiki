* API endpoint: `/ajax/projects/:project_id/admins/`
* HTTP method: `POST`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    


#### Request body parameters 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
userId      |  integer  |  The unique identifier of the user to be added.   


#### Response codes

Code  |  Reason
------|-----------------------------------------
 201  |  The user has been added successfully.   
 400  |  The user that is supposed to be added and identified by userId in the request body was not found in the database.
 401  |  The user that has been signed with the request is not member of the administrators group and therefore not allowed to add users to the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted.

#### Response

An [[User API Response]] objects containing all administrators of the group.

````````````````````````````
{
  "users": [
    {
       "id": 12
       "display_name": "george", 
       "email": "eric@best.uk"
    }, {
      "id": 11,
      "display_name": "eric", 
      "email": "eric@cantona.fr"
    }
  ]
}
````````````````````````````