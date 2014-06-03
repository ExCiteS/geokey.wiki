* API endpoint: `/ajax/apps/:app_id/`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
app_id    |  integer  |  The unique identifier for a application.    


#### Request body parameters

N/A

#### Response codes

Code  |  Reason
------|-----------------------------------------
 20a  |  The application has been deleted successfully.   
 403  |  The user that has been signed with the request is not the owner of this application and therefore not allowed to deleted the app. 
 404  | The application was not found in the data base.

#### Response:

N/A