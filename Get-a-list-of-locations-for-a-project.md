* API endpoint: `/api/projects/:project_id/locations/`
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
 200  | The list has been returned successfully.
 403  | The user signed with request is not allowed to contribute to the project and can therefore not access the list of locations. 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.

#### Response

A [GeoJSON FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) of all locations available for the project. The properties of each feature correspond to [[Location API response]] object properties. 

````````````````````````````
{
    "type": "FeatureCollection",
    "features": [
        {
            "id": 58,
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [-0.134040713310242, 51.52447878755655]
            },
            "properties": {
                "name": "Victoria Memorial",
                "description": "It's at Buckingham Palace",
                "status": "active",
                "created_at": "2014-04-23T10:20:18.799Z"
            }
        }
    ]
}
````````````````````````````