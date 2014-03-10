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
status      |  Int      |  Must be one of: `0` – Active, `1` – Inactive   
isprivate   |  Boolean  |  `true` – If project shall be private, `false` – If project shall be public   
everyonecontributes     |  Boolean  |  `true` – If every registered user of the platform is allowed to contribute data to the project. `false` – If only members of either the administrator or contributor group are allowed to contribute data to the project.    
 
#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project     | Object    | The updated [project object](Response-Object%3A-Project).

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The project has been updated successfully.   
 400  |  The project has been updated successfully.   
 403  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to update the project.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.

#### Example response:

````````````````````````````
{
  "project": {
    "id": 26,
    "status": 0, 
    "name": "Public Project", 
    "description": "Test description", 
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
      "name": "Administrators", 
      "users": [
        {
           "id": 12,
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
    }, 
    "contributors": {
      "id": 18, 
      "name": "Contributors", 
      "users": []
    }
  }
}
````````````````````````````