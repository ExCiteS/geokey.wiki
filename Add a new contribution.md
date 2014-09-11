* API endpoint: `/api/projects/:project_id/contributions/`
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
properties      | Object    | Attributes of the contribution.

##### Properties object members

Parameter        | Type      | Description
-----------------|-----------|--------------------------------------
category         | Integer   | Unique identifier of the category that should be used to validate the contribution.
location         | Object    | Details of the location of the contribution. See [[Location API response]] for description. If `id` is present, existing location will be used for the contribution, otherwise a new location will be created. 

The `properties` object further contains an arbitrary number of members representing fields defined through the contribution type and their values for that specific contribution.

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
        "attributes": {
            "key_1": "value 1",
            "key_2": 12,
        },
        "key_1": "value 1",
        "key_2": 12,
        "category": 27,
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
 201  | The contribution has been saved successfully.
 400  | The request data is not valid. This can be due to one the following reasons:<br>An existing location has been provided for the contribution that is private an may not be used for contributions to the given project, or the location does not exist.<br>One or more attributes provided with the contribution not valid according to the category definition.
 403  | The user signed with request is not allowed to contribute to the project. 
 404  | The project identified by the given `project_id` could not be found in the database or the project has been deleted.

#### Response

A [[Contribution API response]] object. 

````````````````````````````
{
    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.134040713310242,
            51.52447878755655
        ]
    },
    "category": {
        "id": 112,
        "name": "contributiontype 112",
        "description": "contributiontype 112 description",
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
        "category": 112,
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
            "name": "location 211",
            "description": "location 211 description",
            "created_at": "2014-06-05T10:42:41.522Z"
        },
        "attributes": {
            "key_2": 12,
            "key_1": "value 1"
        }
    }
}
````````````````````````````