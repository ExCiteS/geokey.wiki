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
#### Example

````````````````````````````
{
    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.134040713310242,
            51.52447878755655
        ]
    },
    "observationtype": {
        "id": 112,
        "name": "observationtype 112",
        "description": "observationtype 112 description",
        "fields": [
            {
                "id": 48,
                "name": "numericfield 24",
                "key": "key_2",
                "fieldtype": "NumericField",
                "description": "numericfield 24 description",
                "required": false,
                "minval": null,
                "maxval": null
            },
            {
                "id": 47,
                "name": "textfield 24",
                "key": "key_1",
                "fieldtype": "TextField",
                "description": "textfield 24 description",
                "required": false
            }
        ]
    },
    "type": "Feature",
    "id": 95,
    "properties": {
        "status": "active",
        "observationtype": 112,
        "review_comment": null,
        "creator": {
            "id": 907,
            "display_name": "display_name906"
        },
        "updator": null,
        "created_at": "2014-06-05T10:42:41.556Z",
        "version": 1,
        "location": {
            "id": 211,
            "name": "name_207",
            "description": "name_207 description",
            "created_at": "2014-06-05T10:42:41.522Z"
        },
        "key_2": 12,
        "key_1": "value 1"
    }
}
````````````````````````````