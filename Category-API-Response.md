#### Response parameters

Parameter   | Type      | Description                               | Compact object | Complete object
------------|-----------|-------------------------------------------|----------------|----------------
id          | Integer   | A unique identifier for the contribution type. | ✔ | ✔
name        | String    | A name for the contribution type. | ✔ | ✔
description | String    | A detailed description of the nature of the contribution type. |   | ✔
status      | String    | `active` or `inactive` |  | ✔
fields      | Array     | An Array of [[Field API Response]] objects. |  | ✔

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
      "name": "Country",
      "key": "country"
      "description": "Select a country", 
      "required": false, 
      "fieldtype": "LookupField",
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
    }, 
    {
      "id": 33, 
      "name": "Name",
      "key": "name",
      "description": "The name of the company", 
      "fieldtype": "TextField",
      "required": false
    }
  ]
}
````````````````````````````