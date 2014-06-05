* API endpoint: `/api/projects/:project_id/mycontributions/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
view_id         | Integer   | A unique identifier for the view.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The view has been returned successfully.
 403  |  The user signed with the request is not allowed to access the project.
 404  |  The user signed with the request is not a contributor of the project.

#### Response

A [[View API response]] object.

````````````````````````````
{
  "id": 66, 
  "name": "View name", 
  "description": "View description",
  "status": "active", 
  "created_at": "2014-01-23T12:30:48.231Z"
  "observations": {
    "type": "FeatureCollection",
    "features": [...]
  }
}
````````````````````````````