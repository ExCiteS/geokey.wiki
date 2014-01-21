#### Response parameters

Parameter   | Type      | Description
------------|-----------|-------------------------------------------
id          | Integer   | A unique identifier for the feature type.
name        | String    | A name for the feature type.
description | String    | A detailed description of the nature of the feature type.
status      | Integer   | `0` – if active; `1` – if inactive
fields      | Array     | An Array of [field objects](Response-Object%3A-Field).

#### Example response

````````````````````````````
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
````````````````````````````