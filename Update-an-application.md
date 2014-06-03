* API endpoint: `/ajax/apps/:app_id/
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
app_id    |  integer  |  The unique identifier for a application.    


#### Request body parameters

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged. 

Parameter    | Type      | Description
-------------|-----------|--------------------------------------
description  |  String   | The detailed description of the nature of the application.

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The application has been updated successfully.   
 403  |  The user that has been signed with the request is not the owner of this application and therefore not allowed to update the app. 
 404  | The application was not found in the data base.

#### Response:

An [[Application API Response]] object.

````````````````````````````
{

}
````````````````````````````
