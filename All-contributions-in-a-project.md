* API endpoint: `/api/projects/:project_id/maps/all-contributions/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The view has been returned successfully.
 403  |  The user signed with the request is not allowed to access the project. <br> The user is not an administrator of the project.
 404  |  The project was not found in the data base.

#### Response

[GeoJSON FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) of all observations in the project.

````````````````````````````
{
  "type": "FeatureCollection",
  "features": [...]
}
````````````````````````````