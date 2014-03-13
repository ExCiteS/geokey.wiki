#### Reponse parameters

Parameter   | Type       | Description
------------|------------|--------------------------------------
id          |  integer   |  A unique identifier for a project.    
name        |  String    |  The name of the project.   
description |  String    |  Optional. The detailed description of the nature of the project.    
created_at  |  Timestamp |  Date and time, when the project was created.   
status      |  Integer   |  `active` or `inactive`
isprivate   |  Boolean   |  `true` – If project shall be private, `false` – If project shall be public   
everyonecontributes      |  Boolean  |  `true` – If every registered user of the platform is allowed to contribute data to the project. `false` – If only members of either the administrator or contributor group are allowed to contribute data to the project.
views       | Array      | A list of [[View API Response]] objects assigned to this project.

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
  ]
}
````````````````````````````