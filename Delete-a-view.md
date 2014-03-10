* API endpoint: `/ajax/projects/{project_id}/views/{view_id}`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.
view_id     |  integer  |  The unique identifier for a view.

#### Request body parameters

N/A

#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
success     | String    | Success message

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The view has been deleted successfully.   
 401  |  The user that has been identified with the request is not member of the project's administrators group and therefore not allowed to delete the view.   
 404  |  The project identified by the given project_id could not be found in the database or the project has been deleted. <br> The view identified by the given view_id could not be found in the database or the project has been deleted. 

#### Example response:

````````````````````````````
{
  "success": "The view has been deleted."
}
````````````````````````````