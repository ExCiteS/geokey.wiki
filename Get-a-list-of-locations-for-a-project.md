* API endpoint: `/api/projects/:project_id/locations`
* HTTP method: `GET`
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
 200  | The list has been returned successfully.
 403  | The user signed with request is not allowed to contribute to the project and can therefore not access the list of locations. 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.

#### Response

A [GeoJSON FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) of all locations available for the project. The properties of each feature correspond to [[Location API response]] object properties. 

````````````````````````````

````````````````````````````