#### Response parameters

Parameter    | Type      | Description
-------------|-----------|-------------------------------------------
id           | Integer   | A unique identifier for the feature type.
name         | String    | A name for the field.
description  | String    | A detailed description of the nature of the field.
key          | String    | The key for the field. Used in API responses and when creating or updating an observation to identify the value for the field.
fieldtype    | String    | One of `TextField`, `NumericField`, `TrueFalseField`, `DateTimeField`, `LookupField`
status       | String    | `active` or `inactive`
minval       | Numeric   | Optional, only available if the field is of type NumericField. The minimum value allowed as input for this field.
maxval       | Numeric   | Optional, only available if the field is of type NumericField. The maximum value allowed as input for this field.
lookupvalues | Array     | Optional, only available if the field is of type LookupField. An Array of [lookup value objects](Reponse-Field%3A-LookupValue).

#### Example
````````````````````````````
{
  "id": 34, 
  "name": "Country",
  "key": "country",
  "description": "Select a country", 
  "required": false, 
  "status": "active", 
  "lookupvalues": [
    {
      "id": 19, 
      "name": "United Kingdom"
    }, 
    {
      "id": 20, 
      "name": "France"
    }, 
    {
      "id": 21, 
      "name": "United States"
    }
  ], 
}
````````````````````````````