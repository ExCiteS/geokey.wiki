* API endpoint: `/api/projects/:project_id/observations`
* HTTP method: `POST`
* Authorisation: OAtuth2

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 201  | The observation has been saved successfully.
 400  | The request data is not valid. This can be due to:<br>
 403  | The user signed with request is not allowed to contribute to the project. 
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.

#### Response

A [[Project API response]] object.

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