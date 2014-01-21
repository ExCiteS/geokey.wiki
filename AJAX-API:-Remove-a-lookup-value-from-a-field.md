* API endpoint: `/ajax/projects/{project_id}/featuretypes/{featuretype_id}/fields/{field_id}/lookupvalues/{value_id}`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters

Parameter      | Type      | Description
---------------|-----------|--------------------------------------
project_id     | integer   | The unique identifier for a project.
featuretype_id | integer   | The unique identifier for a feature type.
field_id       | integer   | The unique identifier for a field.
value_id       | integer   | The unique identifier for a lookup value.

#### Request body parameters 

N/A

#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
field       |  Object   |  A [field object](Response-Object%3A-Field) of the updated field.

#### Response codes

Code  |  Reason
------|-----------------------------------------
200   | The lookup value has been removed successfully.
401   | The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to update the field.
404   | The project identified by project_id was not found in the database or has been deleted. <br> The feature type identified by featuretype_id was not found in the database or is not assigned to the project. <br> The field identified by field_id was not found in the database or is not assigned to the feature type. <br> The lookup value identified by value_id was not found in the database or is not assigned to the field. 

#### Example response

````````````````````````````
{ 
  "field": {
    "id": 34, 
    "name": "Lookup field",
    "description": "Lookup field description", 
    "required": false, 
    "status": 0, 
    "lookupvalues": [
      {
        "id": 19, 
        "name": "Gonzo",
        "status": 1
      }
    ], 
  }
}
````````````````````````````