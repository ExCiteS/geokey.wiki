#### API endpoints

Depending on your role within the project, there are different endpoints for getting a single observation. 

##### Project Administrators

* API endpoint: `/api/projects/:project_id/maps/all-contributions/contributions/:contribution_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project administrators only. If you are not a project administrator, the service will response with a `403 Permission Denied` status code.

##### Project Contributors

* API endpoint: `/api/projects/:project_id/maps/my-contributions/contributions/:contribution_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to project contributors only. If you are not a project contributor, the service will response with a `403 Permission denied` status code.

##### Members of user groups assigned to views

* API endpoint: `/api/projects/:project_id/maps/:map_id/contributions/:contribution_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

This endpoint is available to members of user groups that are assigned to that view and are permitted to edit data. If the authenticated user is not member of any group with editing permissions, the service will response with a `403 Permission denied` status code.

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.
view_id         | Integer   | Optional. The unique identifier for the view.
contribution_id  | Integer   | Optional. The unique identifier for the observation.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The observation has been returned successfully.
 403  |  The observation is not accessible through this endpoint. See above for details. 
 404  |  The project identified by the given ID could not be found in the database. <br> The view identified by the given ID could not be found in the database. <br> The observation identified by the given ID could not be found in the database.

#### Response

A full [[Contribution API response]] object.

#### Example

````````````````````````````
{
    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.134040713310242,
            51.52447878755655
        ]
    },
    "contributiontype": {
        "id": 112,
        "name": "observationtype 112",
        "description": "observationtype 112 description",
        "fields": [
            {
                "id": 48,
                "name": "numericfield 24",
                "key": "key_2",
                "fieldtype": "NumericField",
                "description": "numericfield 24 description",
                "required": false,
                "minval": null,
                "maxval": null
            },
            {
                "id": 47,
                "name": "textfield 24",
                "key": "key_1",
                "fieldtype": "TextField",
                "description": "textfield 24 description",
                "required": false
            }
        ]
    },
    "type": "Feature",
    "id": 95,
    "properties": {
        "status": "active",
        "contributiontype": 112,
        "review_comment": null,
        "creator": {
            "id": 907,
            "display_name": "display_name906"
        },
        "updator": null,
        "created_at": "2014-06-05T10:42:41.556Z",
        "version": 1,
        "location": {
            "id": 211,
            "name": "name_207",
            "description": "name_207 description",
            "created_at": "2014-06-05T10:42:41.522Z"
        },
        "attributes": {
            "key_2": 12,
            "key_1": "value 1"
        },
        "comments": []
    }
}
````````````````````````````