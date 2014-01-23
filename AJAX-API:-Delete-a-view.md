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

#### Example response:

````````````````````````````
{
  "success": ""The view has been deleted."
}
````````````````````````````