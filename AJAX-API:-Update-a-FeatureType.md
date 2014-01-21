* API endpoint: `/ajax/projects/{project_id}/featuretypes/{featuretype_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type       | Description
---------------|---------|--------------------------------------
project_id     | integer | The unique identifier for a project.
featuretype_id | integer | The unique identifier for a feature type.


#### Request body parameters 

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged.

Parameter   | Type      | Description
------------|-----------|--------------------------------------
description |  String   |  The detailed description of the nature of the project.    
status      |  integer  |  Must be one of: `0` – Active, `1` – Inactive 


#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
featuretype |  Object   |  A [feature type object](Response-Object%3A-FeatureType) of the updated feature type.


#### Response codes

Code  |  Reason
------|-----------------------------------------


#### Example response

````````````````````````````
{ 
  "featuretype": {
    "id": 17, 
    "name": "Feature type", 
    "description": "new description",
    "status": 0, 
    "fields": [
      {
        "id": 34, 
        "name": "Lookup field",
        "description": "Lookup field description", 
        "required": false, 
        "status": 0, 
        "lookupvalues": [
          {
            "status": 1, 
            "id": 19, 
            "name": "Gonzo"
          }
        ], 
      }, 
      {
        "id": 33, 
        "name": "Text field",
        "description": "Text field description", 
        "status": 0, 
        "required": false
      }
    ]
  }
}
````````````````````````````