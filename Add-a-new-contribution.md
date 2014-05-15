* API endpoint: `/api/projects/:project_id/observations/`
* HTTP method: `POST`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
type            | String    | Must be `Feature`
geometry        | String    | A valid [GeoJSON geometry](http://geojson.org/geojson-spec.html#geometry-objects).
properties      | Object    | Attributes of the observation.

##### Properties object members

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
observationtype | integer   | Unique identifier of the observation type that should be user to valide the contribution.
location        | Object    | Details of the location of the observation. See [[Location API response]] for description. If `id` is present, the existing location will be user for the observation, otherwise a new observation will be created. 

The `properties` object further contains an arbitrary number of members representing the fields defined through the observation type and their values for that specific observation.

##### Example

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
        "key_1": "value 1",
        "key_2": 12,
        "observationtype": 27,
        "location": {
            "id": 25,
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

#### Response codes

Code  |  Reason
------|-----------------------------------------
 201  | The observation has been saved successfully.
 400  | The request data is not valid. This can be due to one the following reasons:<br>An existing location has been provided for the observation that is private an may not be used for contributions to the given project or the location does not exist.<br>One or more attributes provided with the observation not valid according to the observation type definition.
 403  | The user signed with request is not allowed to contribute to the project. 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.

#### Response

A [[Observation API response]] object. 

````````````````````````````
{
    "id": 15,
    "type": "Feature",
    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.134046077728271,
            51.52439200896907
        ]
    },
    "properties": {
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