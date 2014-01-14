#### Reponse parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
id          |  integer  |  A unique identifier for the user group.    
name        |  String   |  The name of the user group.   
users       |  Array    |  Array of [user objects](Response-Object%3A-User).

#### Example

````````````````````````````
{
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
````````````````````````````