* API endpoint: `/api/projects/:project_id/data-groupings/all-contributions/`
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
 200  |  The map has been returned successfully.
 403  |  The user signed with the request is not allowed to access the project.
 404  |  The project was not found in the data base.

#### Response

[GeoJSON FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) of [[Contribution API response]] objects representing all observations in the project.

````````````````````````````
{
  "type": "FeatureCollection",
  "features": [...]
}
````````````````````````````