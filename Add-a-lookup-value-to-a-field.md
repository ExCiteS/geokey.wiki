* API endpoint: `/ajax/projects/:project_id/observationtypes/:observationtype_id/fields/:field_id/lookupvalues/`
* HTTP method: `POST`
* Authorisation: Required

#### Request URL parameters

Parameter          | Type      | Description
-------------------|-----------|--------------------------------------
project_id         | integer   | The unique identifier for a project.
observationtype_id | integer   | The unique identifier for a feature type.
field_id           | integer   | The unique identifier for a field.

#### Request body parameters 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
name        |  String   |  The lookup value.

#### Response codes

Code  |  Reason
------|-----------------------------------------
201   | The lookup value has been updated successfully.
403   | The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to update the field.
404   | The project identified by project_id was not found in the database or has been deleted. <br> The feature type identified by featuretype_id was not found in the database or is not assigned to the project. <br> The field identified by field_id was not found in the database or is not assigned to the feature type.

#### Example response

A [[Field API Response]] object

````````````````````````````
{ 
  "field": {
    "id": 34, 
    "name": "Lookup field",
    "description": "Lookup field description", 
    "required": false, 
    "status": "active", 
    "lookupvalues": [
      {
        "id": 19, 
        "name": "Gonzo",
        "status": 0
      }
    ], 
  }
}
````````````````````````````