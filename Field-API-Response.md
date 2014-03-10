#### Response parameters

Parameter    | Type      | Description
-------------|-----------|-------------------------------------------
id           | Integer   | A unique identifier for the feature type.
name         | String    | A name for the field.
description  | String    | A detailed description of the nature of the field.
status       | Integer   | `0` – if active; `1` – if inactive
minval       | Numeric   | Optional, only available if the field is of type NumericField. The minimum value allowed as input for this field.
maxval       | Numeric   | Optional, only available if the field is of type NumericField. The maximum value allowed as input for this field.
lookupvalues | Array     | Optional, only available if the field is of type LookupField. An Array of [lookup value objects](Reponse-Field%3A-LookupValue).

#### Example
````````````````````````````
{
  "id": 34, 
  "name": "Lookup field",
  "description": "Lookup field description", 
  "required": false, 
  "status": "active", 
  "lookupvalues": [
    {
      "status": 0, 
      "id": 19, 
      "name": "Gonzo"
    }
  ], 
}
````````````````````````````