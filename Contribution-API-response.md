#### Response parameters

An observation response object is encoded in [GeoJSON](http://geojson.org/). The `properties` objects holds the following members


Parameter       | Type       | Description                          | Compact object | Complete object
----------------|------------|--------------------------------------|----------------|------------------
status          | String     | The status of the observation can be either `active` or `review`. | ✔ | ✔
version         | integer    | The current update iteration of the observation. | ✔ | ✔
created_at      | DateTime   | Date when the observation has been created of last updated. | ✔ | ✔
category        | integer    | A compact [[Category API Response]] object. | ✔ | ✔
location        | Object     | A compact [[Location API response]] object, without geometry. | ✔ | ✔
creator         | Object     | A [[User API response]] representing the creator of the observation | ✔ | ✔
updator         | Object     | A [[User API response]] representing the user who updated the observation. Is `null` if the observation has not been updated. | ✔ | ✔
review_comment  | String     | If the observation has been flagged for review, this is the comment on the review. | ✔ | ✔
comments         | Array     | An array of [[Comment API response]] objects of all comments for the contribution. |   | ✔
is_owner  | Boolean     | Indicates if the requesting user is owner of the observation. | ✔ | ✔

The `properties` object further contains an arbitrary number of members representing the fields defined through the observation type and their values for that specific observation. These members are not included in a compact object.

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
    "category": {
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
            "name": "name_207",
            "description": "name_207 description",
            "created_at": "2014-06-05T10:42:41.522Z"
        },
        "attributes": {
            "key_2": 12,
            "key_1": "value 1"
        }
    }
}
````````````````````````````