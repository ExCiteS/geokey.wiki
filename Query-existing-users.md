* API endpoint: `/ajax/users/?query={query_string}`
* HTTP method: `GET`
* Authorisation: Required

#### Request URL parameters

Parameter    | Type    | Description
-------------|---------|--------------------------------------
query_string | String  | The query string to be used to filter the list of users.


#### Request body parameters 

N/A


#### Response codes

Code  |  Reason
------|-----------------------------------------
 201  |  The user has been added successfully.   
 400  |  The user that is supposed to be added and identified by userId in the request body was not found in the database.    
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to add users to the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted. <br> The user group identified by group_id was not found in the database or is not assigned to the project.

#### Response

An array [[User API Response]] objects that match the query string.

````````````````````````````
{
  [
    {
       "id": 12
       "display_name": "george",
       "email": "eric@best.uk"
    }, {
      "id": 11,
      "display_name": "eric"
      "email": "eric@cantona.fr"
    }
  ]
}
````````````````````````````