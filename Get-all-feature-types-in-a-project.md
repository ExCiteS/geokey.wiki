* API endpoint: `/api/projects/{project_id}/featuretypes`
* HTTP method: `GET`
* Authorisation: Required

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 
 
#### Response fields

Parameter    | Type      | Description
-------------|-----------|--------------------------------------
featuretypes | Array     | Array of [featuretypes](Response-Object%3A-FeatureType) in the project.

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The list of featuretypes has been returned successfully.
 401  |  The project is not public and the user that has been identified with the request is not member of the administrators or contributors group and therefore not allowed to access the project and its feature types.
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.