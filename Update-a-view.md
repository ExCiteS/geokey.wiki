* API endpoint: `/ajax/projects/:project_id/views/:view_id/`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.
view_id     |  integer  |  The unique identifier for a view.

#### Request body parameters

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged. 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
description |  String   |  The detailed description of the nature of the view.
 
#### Response fields

Code  |  Reason
------|-----------------------------------------
 200  |  The view has been updated successfully.   
 401  |  The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to update the view.  
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.

#### Example response:

A minified [[View API Response]] object, not containing user groups. 

````````````````````````````
{
  "view": {
    "id": 66, 
    "name": "View name", 
    "description": "View description",
    "status": "active", 
    "created_at": "2014-01-23T12:30:48.231Z", 
    "creator": {
      "id": 391,
      "username": "eric", 
      "first_name": "Eric", 
      "last_name": "Cantona", 
      "email": "eric@cantona.fr"
    }
  }
}
````````````````````````````