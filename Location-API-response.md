#### Response parameter

Parameter   | Type      | Description                              | Compact object | Complete object
------------|-----------|------------------------------------------|----------------|------------------
id          | Integer   | A unique identifier for the location. | ✔ | ✔
name        | String    | A name for the location. | ✔ | ✔
description | String    | A detailed description of the nature of the location. |  | ✔
status      | String    | `active` or `review` |  | ✔
created_at  | DateTime  | The date when the location has been created. |  | ✔

#### Example

````````````````````````````````````````
"location": {
    "id": 58,
    "name": "UCL",
    "description": "UCL's main quad",
    "status": "active",
    "created_at": "2014-03-24T13:02:09.920Z"
}
````````````````````````````````````````