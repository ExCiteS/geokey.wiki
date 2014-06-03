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
        "display_name": "peter", 
        "email": "peter@schmeichel.dk", 
        "id": 438
      }, 
      {
        "display_name": "carlos", 
        "email": "carlos@valderama.de", 
        "id": 437
      }
    ]
  }
}
````````````````````````````