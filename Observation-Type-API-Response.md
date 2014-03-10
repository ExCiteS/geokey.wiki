#### Response parameters

Parameter   | Type      | Description
------------|-----------|-------------------------------------------
id          | Integer   | A unique identifier for the feature type.
name        | String    | A name for the feature type.
description | String    | A detailed description of the nature of the feature type.
status      | String    | `active` or `inactive`
fields      | Array     | An Array of [field objects](Response-Object%3A-Field).

#### Example response

````````````````````````````
{
  "id": 17, 
  "name": "Trash bins", 
  "description": "Trash bins around Warren Street Station",
  "status": "active",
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