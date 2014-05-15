* API endpoint: `/api/projects/:project_id/locations/:location_id/`
* HTTP method: `PUT`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
location_id     | Integer   | A unique identifier for the location. 

#### Request body parameters

Partial updates are allowed. If a key is not present the attribute remains unchanged. 

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
geometry        | String    | A valid [GeoJSON geometry](http://geojson.org/geojson-spec.html#geometry-objects).
properties      | Object    | Attributes of the observation.

The `properties` object may contain the following members. Partial updates are allowed. If a key is not present the attribute remains unchanged. 

Parameter   | Type      | Description
------------|-----------|-------------------------------------------
name        | String    | A name for the location.
description | String    | A detailed description of the nature of the location.
status      | String    | `active` or `review`
private     | Booolean  | Indicates of the location is private (`true`) or public (`false`)
private_for_project | integer | Unique identifier of the project the location has been assigned to. If set the private location may be used for contributions in the project. 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  | The location has been updated successfully.
 400  | The data posted with the request is invalid. The location update has not been saved to the data base. 
 403  | The user signed with request is not allowed to contribute to the project and can therefore not access the list of locations. 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.

#### Response

A [GeoJSON Feature](http://geojson.org/geojson-spec.html#feature-objects) of all locations available for the project. The properties of each feature correspond to [[Location API response]] object properties. 

````````````````````````````
{
    "id": 1,
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.140612125396729,
            51.501763857255106
        ]
    },
    "properties": {
        "name": "Victoria Memorial",
        "description": "It's at Buckingham Palace",
        "status": "active",
        "created_at": "2014-04-23T10:20:18.799Z"
    }
}
````````````````````````````