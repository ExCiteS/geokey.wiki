#### Response parameters

Parameter   | Type      | Description                         | Compact object | Complete object
------------|-----------|-------------------------------------|----------------|----------------
id          | integer   |  A unique identifier for a project. | ✔              | ✔   
name        | String    |  The name of the project.           | ✔              | ✔   
description | String    |  Optional. The detailed description of the nature of the project. | ✔              | ✔ 
created_at  | Timestamp |  Date and time, when the project was created. | ✔              |  
isprivate   | Boolean   |  Indicates if the project is a private project. | ✔              |  
is_admin    | Boolean   |  Indicates if the requesting user is admin of the project. | ✔              | 
is_involved | Boolean   |  Indicates if the requesting user is involved in the project, i.e. she is either admin or member of one of the user groups assigned to the project. | ✔              | ✔
can_contribute | Boolean   | Indicates if the requesting user can contribute to the project. | ✔              | 
can_moderate  | Boolean   | Indicates if the requesting user can moderate data in the project. | ✔              | 
can_access_all_contributions | Boolean   | Indicates if the requesting user can access the all-contributions map. | ✔              | 
num_maps   | Integer   | The number of views the requesting user is allowed to access.| ✔              | 
num_contributions | Integer   | The overall number of locations available for new contributions to the project. | ✔              | 
num_contributions | Integer   | The overall number of observations contributed to the project. | ✔              | 
user_contributions | Integer   | The number of observations the user signed with the request has contributed to the project. | ✔              | 
maps       | Array     | A list of [[Map API Response]] objects assigned to this project. | ✔              | 
categories | Array | A list of [[Contribution Type API Response]] objects assigned to the project | ✔              | 

#### Example

````````````````````````````
{
  "id": 26,
  "name": "The project name", 
  "description": "A project description", 
  "created_at": "2014-01-14T14:05:51.349Z", 
  "isprivate": false,
  "is_admin": true,
  "is_involved": true,
  "can_contribute": true,
  "user_contributions": 12,
  "num_contributions": 30,
  "num_maps": 1,
  "maps": [
    {
      "id": 3,
      "name": "Map name",
      "description": "Map description",
      "status": "active"
      "created_at": "2014-03-13T15:42:31.982Z",
      "num_observations": 15
    }
  ],
  "contributiontypes": [
    {
      "id": 17, 
       "name": "Trash bins", 
       "description": "Trash bins around Warren Street Station",
       "status": "active",
       "fields": [
         {
           "id": 34, 
           "name": "Lookup field",
           "description": "Lookup field description", 
           "required": false, 
           "status": "active", 
           "lookupvalues": [
             {
               "id": 19, 
               "name": "Gonzo"
             }
           ], 
         }, 
         {
           "id": 33, 
           "name": "Text field",
           "description": "Text field description", 
           "status": "active", 
           "required": false
         }
       ]
     }
  ]
}
````````````````````````````