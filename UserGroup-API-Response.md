#### Reponse parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
id          | Integer  | A unique identifier for the user group.    
name        | String   | The name of the user group.   
users       | Array    | Array of [[User API Response]] objects.

#### Example

````````````````````````````
{
  "usergroup": {
    "id": 363, 
    "name": "Map Viewers",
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
    ]
  }
}
````````````````````````````