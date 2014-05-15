#### API endpoints

Depending on your role within the project, there are different endpoints for updating an observation. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/observations/:observation_id/`
* HTTP method: `PUT`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/mycontributions/:observation_id/`
* HTTP method: `PUT`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/views/:view_id/:observation_id/`
* HTTP method: `PUT`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
view_id         | Integer   | **Optional.** A unique identifier for the view.
observation_id  | Integer   | A unique identifier for the observation.

#### Request body parameters

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
type            | String    | Must be `Feature`
geometry        | String    | A valid [GeoJSON geometry](http://geojson.org/geojson-spec.html#geometry-objects).
properties      | Object    | Attributes of the observation.

##### Properties object members

The `properties` object contains an arbitrary number of members representing the fields defined through the observation type and their updated values for that specific observation. Field keys that are not present in the object remain unchanged. 

##### Example

````````````````````````````
{
    "properties": {
        "key_2": 12
     }
}
````````````````````````````

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  | The observation has been saved successfully.
 400  | One or more attributes provided with the observation not valid according to the observation type definition.
 403  | The user signed with request is not allowed to edit the observation (refer to [API endpoints](#api-endpoints) for clearification). 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.

#### Response

A [[Observation API response]] object. 

````````````````````````````
{
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.134046077728271,
            51.52439200896907
        ]
    },
    "properties": {
        "id": 15,
        "status": "active",
        "version": 1,
        "created_at": "2014-03-24T13:02:09.937Z",
        "key_1": "value 1",
        "key_2": 12,
        "observationtype": 27,
        "location": {
            "id": 58,
            "name": "UCL",
            "description": "UCL's main quad",
            "status": "active",
            "created_at": "2014-03-24T13:02:09.920Z",
            "private": true,
            "private_for_project": null
        }
    }
}
````````````````````````````