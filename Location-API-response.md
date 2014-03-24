#### Response parameter

Parameter   | Type      | Description
------------|-----------|-------------------------------------------
id          | Integer   | A unique identifier for the location.
name        | String    | A name for the location.
description | String    | A detailed description of the nature of the location.
status      | String    | `active` or `review`
created_at  | DateTime  | The date when the location has been created.
private     | Booolean  | Indicates of the location is private (`true`) or public (`false`)
private_for_project | integer | Unique identifier of the project the location has been assigned to. If set the private location may be used for contributions in the project. 

#### Example

````````````````````````````````````````
"location": {
    "id": 58,
    "name": "UCL",
    "description": "UCL's main quad",
    "status": "active",
    "created_at": "2014-03-24T13:02:09.920Z",
    "private": true,
    "private_for_project": null
}
````````````````````````````````````````