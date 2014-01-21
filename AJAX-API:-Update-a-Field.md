* API endpoint: `/ajax/projects/{project_id}/featuretypes/{featuretype_id}/fields/{field_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter      | Type      | Description
---------------|-----------|--------------------------------------
project_id     | integer   | The unique identifier for a project.
featuretype_id | integer   | The unique identifier for a feature type.
field_id       | integer   | The unique identifier for a field.

#### Request body parameters 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
description |  String   |  The detailed description of the nature of the feature type.    
status      |  integer  |  Must be one of: `0` – Active, `1` – Inactive 

#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
field       |  Object   |  A [field object](Response-Object%3A-Field) of the updated field.

Code  |  Reason
------|-----------------------------------------
200   | The field has been updated successfully.
400   | The values that were provide for the parameters were invalid; e.g., an invalid status code has been provided. 
401   | The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to update the field.
404   | The project identified by project_id was not found in the database or has been deleted. <br> The feature type identified by featuretype_id was not found in the database or is not assigned to the project. <br>
The field identified by field_id was not found in the database or is not assigned to the feature type.

#### Example response

````````````````````````````
{ 
  "field": {
    "id": 41, 
    "name": "Text field",
    "description": "Text field description", 
    "status": 1, 
    "required": false
  }
}
````````````````````````````