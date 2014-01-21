* API endpoint: `/ajax/projects/{project_id}/featuretypes/{featuretype_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type       | Description
---------------|---------|--------------------------------------
project_id     | integer | The unique identifier for a project.
featuretype_id | integer | The unique identifier for a feature type.


#### Request body parameters 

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
    "status": 0, 
    "fields": [
      {
        "status": 0, 
        "description": "Lookup field description", 
        "required": false, 
        "lookupvalues": [
          {
            "status": 1, 
            "id": 19, 
            "name": "Gonzo"
          }
        ], 
        "id": 34, 
        "name": "Lookup field"
      }, 
      {
        "status": 0, 
        "description": "Text field description", 
        "required": false, 
        "id": 33, 
        "name": "Text field"
      }
    ], 
    "id": 17, 
    "name": "Feature type", 
    "description": "new description"
  }
}
````````````````````````````