* API endpoint: `/api/projects/:project_id/data-groupings/:grouping_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
grouping_id     | Integer   | A unique identifier for the map.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The map has been returned successfully.
 403  |  The user that has been identified with the request is not eligible to access the map.
 404  |  The map identified by the given ID could not be found in the database, has been deleted or has not been assigned to the project.

#### Response

A [[Data grouping API response]] object.

````````````````````````````
{
  "id": 66, 
  "name": "Map name", 
  "description": "Map description",
  "status": "active", 
  "created_at": "2014-01-23T12:30:48.231Z"
  "contributions": {
    "type": "FeatureCollection",
    "features": [...]
  }
}
````````````````````````````