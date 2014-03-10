#### Response parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
id          | Integer  | A unique identifier for the view.    
name        | String   | The name of the view.
description | String   | The detailed description of the nature of the view.
status      | String   | `active` only
creator     |  Object    |  The [user](Response-Object%3A-User) who created the project.  
created_at  |  Timestamp |  Date and time, when the project was created.   



#### Example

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