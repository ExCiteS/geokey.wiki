* API endpoint: `/api/projects/:project_id/data-groupings/my-contributions/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `404 Not Found` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The data grouping has been returned successfully.
 403  |  The user signed with the request is not allowed to access the project.
 404  |  The project was not found in the data base. <br> The user signed with the request is not a contributor of the project.

#### Response

[GeoJSON FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) of [[Contribution API response]] objects of the user's contributions.

````````````````````````````
{
  "type": "FeatureCollection",
  "features": [...]
}
````````````````````````````