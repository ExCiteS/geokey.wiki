* API endpoint: `/api/projects/:project_id/observationtypes/:observationtype_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
observationtype_id | Integer   | A unique identifier for the observationtype.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The observation type has been returned successfully.
 403  |  The user that has been identified with the request is eligible to access the observation type.
 404  |  The observation type identified by the given ID could not be found in the database, has been deleted or has not been assigned to the project.

#### Response

A [[Observation Type API response]] object.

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