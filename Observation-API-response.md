#### Response parameters

An observation response object is encoded in [GeoJSON](http://geojson.org/). The `properties` objects holds the following members


Parameter       | Type       | Description
----------------|------------|--------------------------------------
id              | integer    |  A unique identifier for the observation type.    
status          | String     | The status of the observation can be either `active` or `review`.
version         | integer    | The current update iteration of the observation.
created_at      | DateTime   | Date when the observation has been created of last updated. 
observationtype | Object     | An [[Observation Type API Response]] object
location        | Object     | An [[Location API response]] object, without geometry.

The properties object further contains an arbitrary number of members representing the fields defined through the observation type and their values for that specific observation.

#### Example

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