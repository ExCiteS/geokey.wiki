* API endpoint: `/ajax/projects/:project_id/observationtypes/:observationtype_id/`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter          | Type       | Description
-------------------|---------|--------------------------------------
project_id         | integer | The unique identifier for a project.
observationtype_id | integer | The unique identifier for a feature type.


#### Request body parameters 

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged.

Parameter   | Type      | Description
------------|-----------|--------------------------------------
description |  String   |  The detailed description of the nature of the feature type.    
status      |  String   |  Must be one of: `active`, `inactive`


#### Response codes

Code  |  Reason
------|-----------------------------------------
201   | The observatiom type has been updated successfully.
400   | The values that were provided for the parameters are invalid; e.g., an invalid status code has been provided. 
403   | The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to update the feature type.
404   | The project identified by project_id was not found in the database or has been deleted. <br> The feature type identified by featuretype_id was not found in the database or is not assigned to the project.

#### Response

A [[Observation Type API Response]] object not containing fields of the observation type.

````````````````````````````
{
  "id": 17, 
  "name": "Trash bins", 
  "description": "Trash bins around Warren Street Station",
  "status": "active" 
}
````````````````````````````