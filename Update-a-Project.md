* API endpoint: `/ajax/projects/:project_id`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    


#### Request body parameters

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged. 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
description |  String   |  The detailed description of the nature of the project.    
status      |  integer  |  Must be one of: `active` or `inactive`
isprivate   |  Boolean  |  `true` – If project shall be private, `false` – If project shall be public   
everyonecontributes     |  Boolean  |  `true` – If every registered user of the platform is allowed to contribute data to the project. `false` – If only members of either the administrator or contributor group are allowed to contribute data to the project.

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The project has been updated successfully.   
 400  |  The values that were provided for the parameters are invalid; e.g., an invalid status code has been provided. 
 403  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to update the project.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.

#### Response:

A [[Project API response]] not containing the users of the project user groups.

````````````````````````````
{
  "id": 26,
  "status": "active", 
  "name": "The project name", 
  "description": "A project description", 
  "creator": {
    "id": 31,
    "username": "eric", 
    "first_name": "Eric", 
    "last_name": "Cantona", 
    "email": "eric@cantona.fr"
  }, 
  "created_at": "2014-01-14T14:05:51.349Z", 
  "isprivate": false,
  "everyonecontributes": true, 
  "admins": {
    "id": 17, 
    "name": "Administrators"
  }, 
  "contributors": {
    "id": 18, 
    "name": "Contributors"
  }
}
````````````````````````````