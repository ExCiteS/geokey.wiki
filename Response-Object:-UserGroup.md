#### Reponse parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
id          | Integer  | A unique identifier for the user group.    
name        | String   | The name of the user group.   
users       | Array    | Array of [user objects](Response-Object%3A-User).
can_view    | Boolean  | If `true` the members of this group are permitted to access pre-rendered maps of the data through a web-compliant image format (e.g.; PNG, JPEG)  — for instance using a tile map service. Optional; only available in user groups assigned to views.
can_read    | Boolean  | If `true` the members of this group are permitted to access the data and download in machine readable formats — such as JSON, XML or CSV. Optional; only available in user groups assigned to views.
can_edit    | Boolean  | If `true` the members of this group are permitted to edit existing Features and Observations of the View. Optional; only available in user groups assigned to views.

#### Example

````````````````````````````
{
  "usergroup": {
    "id": 363, 
    "name": "Map Viewers",
    "can_view": true, 
    "can_read": false, 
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