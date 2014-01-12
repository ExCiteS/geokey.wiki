The following page documents the API used for asynchronous request from the web-based administration interface.

Use of the API shall be restricted as follows:

* The API shall accept requests only from same-origin web sites
* User authentication shall be accomplished using cookie-based session handling. Therefore always include access credentials with your request.
* All requests must be encoded as ‘application/json’
* All responses are encoded as ‘application/json’ if not stated otherwise

# Update a Project

* API endpoint: `/projects/{project_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    


#### Request body parameters

All parameters are optional. If an parameter is not provided the respective parameter remains unchanged. 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
description |  String   |  The detailed description of the nature of the project.    
status      |  Int      |  Must be one of: `0` – Active, `1` – Inactive   
isprivate   |  Boolean  |  `true` – If project shall be private, `false` – If project shall be public   
everyonecontributes     |  Boolean  |  `true` – If every registered user of the platform is allowed to contribute data to the project. `false` – If only members of either the administrator or contributor group are allowed to contribute data to the project.    
 
#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
id          |  integer  |  A unique identifier for a project.    
name        |  String   |  The name of the project.   
description |  String   |  Optional. The detailed description of the nature of the project.    
creator     |  Object   |  The user who created the project.  
created_at  |  Timestamp |  Date and time, when the project was created.   
isprivate   |  Boolean  |  `true` – If project shall be private, `false` – If project shall be public   
everyonecontributes     |  Boolean  |  `true` – If every registered user of the platform is allowed to contribute data to the project. `false` – If only members of either the administrator or contributor group are allowed to contribute data to the project.    
admins      |  Object  |  A usergroup object providing a list of user objects of administrators of the project. 
contributors |  Object  |  A usergroup object providing a list list of user objects of contributors of the project. 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The project has been updated successfully.   
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to update the project.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.   


# Delete a Project

* API endpoint: `/projects/{project_id}`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    


#### Request body parameters

#### Response fields

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The project has been deleted successfully.   
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to delete the project.   
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.   


# Add a User to a UserGroup

* API endpoint: `/projects/{project_id}/usergroups/{group_id}`
* HTTP method: `PUT`
* Authorisation: Required

#### Request URL parameters 	—	

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
group_id  |  integer  |  The unique identifier for a user group.    


#### Request body parameters 

Parameter   | Type      | Description
------------|-----------|--------------------------------------
userId      |  integer  |  The unique identifier of the user to be added.   


#### Response fields

Parameter   | Type      | Description
------------|-----------|--------------------------------------
id          |  integer  |  A unique identifier for a user group.    
name        |  String   |  The name of the user group.   
users       |  Array    |  An array of user objects that are members of this groups. For documentation refer to...   


#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The user has been added successfully.   
 400  |  The user that is supposed to be added and identified by userId in the request body was not found in the database.    
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to add users to the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted.
The user group identified by group_id was not found in the database or is not assigned to the project.   


# Remove a User from a UserGroup

* API endpoint: `/projects/{project_id}/usergroups/{group_id}/users{user_id}`
* HTTP method: `DELETE`
* Authorisation: Required

#### Request URL parameters 		

Parameter   | Type      | Description
------------|-----------|--------------------------------------
project_id  |  integer  |  The unique identifier for a project.    
group_id    |  integer  |  The unique identifier for a user group.    
user_id     |  integer  |  The unique identifier for the user to be removed from the group.   


#### Request body parameters 

#### Response fields

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The user has been removed successfully.   
 401  |  The user that has been identified with the request is not member of the administrators group and therefore not allowed to remove users from the user group of  the project.   
 404  |  The project identified by project_id was not found in the database or has been deleted. The user group identified by group_id was not found in the database or is not assigned to the project. The user identified by user_id was not found in the database or is not member of the group. 