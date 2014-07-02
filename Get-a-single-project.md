* API endpoint: `/api/projects/:project_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The list of projects has been returned successfully.
 403  |  The project is not public and the user that has been identified with the request is not member of the administrators or contributors group and therefore not allowed to access the project.
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.

#### Response

A full [[Project API response]] object.

````````````````````````````
{
  "id": 26,
  "status": "active", 
  "name": "The project name", 
  "description": "A project description", 
  "created_at": "2014-01-14T14:05:51.349Z", 
  "isprivate": false,
  "is_admin": true,
  "is_involved": true,
  "can_contribute": true,
  "num_contributions" : 12,
  "user_contributions": 12,
  "num_maps": 1,
  "maps": [
    {
      "id": 3,
      "name": "View name",
      "description": "View description",
      "status": "active",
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