* API endpoint: `/api/projects/:project_id/observations`
* HTTP method: `POST`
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
 201  | The observation has been saved successfully.
 400  | The request data is not valid. This can be due to one the following reasons:<br>An existing location has been provided for the observation that is private an may not be used for contributions to the given project or the location does not exist.<br>One or more attributes provided with the observation not valid according to the observation type definition.
 403  | The user signed with request is not allowed to contribute to the project. 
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
        "key_1": "value 1",
        "key_2": 12,
        "created_at": "2014-03-24T13:02:09.937Z",
        "observationtype": {
            "id": 27,
            "name": "observationtype 27",
            "description": "observationtype 27 description",
            "status": "active"
        },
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