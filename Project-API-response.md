#### Reponse parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
id          | integer   |  A unique identifier for a project.    
name        | String    |  The name of the project.   
description | String    |  Optional. The detailed description of the nature of the project.    
created_at  | Timestamp |  Date and time, when the project was created.   
status      | Integer   |  `active` or `inactive`
views       | Array     | A list of [[View API Response]] objects assigned to this project.
observationtypes | Array | A list of [[Observation Type API Response]] objects assigned to the project

#### Example

````````````````````````````
{
  "id": 26,
  "status": "active", 
  "name": "The project name", 
  "description": "A project description", 
  "created_at": "2014-01-14T14:05:51.349Z", 
  "isprivate": false,
  "everyonecontributes": true, 
  "views": [
    {
      "id": 3,
      "name": "View name",
      "description": "View description",
      "status": "active"
      "created_at": "2014-03-13T15:42:31.982Z"
    }
  ],
  "observationtype": [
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