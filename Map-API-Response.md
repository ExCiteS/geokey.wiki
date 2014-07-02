#### Response parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
id          | Integer  | A unique identifier for the map.    
name        | String   | The name of the map.
description | String   | The detailed description of the nature of the map.
status      | String   | `active` only
isprivate   | String   | Indicates if the view is only accessible by members of user groups assigned to the map (`true`) or by everyone who has access to the project (`false`)
created_at  | Timestamp |  Date and time, when the project was created
num_contributions | Integer | The number of observations accessible through that view.
contributions | Object | [GeoJSON FeatureCollection](http://geojson.org/geojson-spec.html#feature-collection-objects) of compact [[Contribution API response]] objects accessible through this view.



#### Example

````````````````````````````
{
  "view": {
    "id": 66, 
    "name": "View name", 
    "description": "View description",
    "status": "active", 
    "isprivate": ture, 
    "created_at": "2014-01-23T12:30:48.231Z",
    "num_observations": 15,
    "observations": {
      "type": "FeatureCollection",
      "features": [...]
    }
  }
}
````````````````````````````