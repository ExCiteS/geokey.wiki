#### Reponse parameters

Parameter   | Type       | Description
------------|------------|--------------------------------------
id          |  integer   |  A unique identifier for a project.    
name        |  String    |  The name of the project.   
description |  String    |  Optional. The detailed description of the nature of the project.    
creator     |  Object    |  The [user](Response-Object%3A-User) who created the project.  
created_at  |  Timestamp |  Date and time, when the project was created.   
status      |  Integer   |  `0` – if active; `1` – if inactive
isprivate   |  Boolean   |  `true` – If project shall be private, `false` – If project shall be public   
everyonecontributes      |  Boolean  |  `true` – If every registered user of the platform is allowed to contribute data to the project. `false` – If only members of either the administrator or contributor group are allowed to contribute data to the project.    
admins      |  Object    |  A [usergroup object](Response-Object%3A-UserGroup) providing a list of users of administrators of the project. 
contributors |  Object   |  A [usergroup object](Response-Object%3A-UserGroup) providing a list list of users of contributors of the project. May be empty.

#### Example

````````````````````````````
{
  "id": 26,
  "status": 0, 
  "name": "Public Project", 
  "description": "Test description" 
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
  }, 
  "contributors": {
    "id": 18, 
    "name": "Contributors", 
    "users": []
  }
}
````````````````````````````