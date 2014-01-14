Public API for third-party applications

## Get a list of all projects

* API endpoint: `/api/projects`
* HTTP method: `GET`
* Authorisation: Required

#### Request URL parameters

N/A
 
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
 200  |  The list of projects has been returned successfully.  