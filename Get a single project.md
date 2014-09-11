* API endpoint: `/api/projects/:project_id/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

Parameter       | Type      | Description
----------------|-----------|--------------------------------------
project_id      | Integer   | A unique identifier for the project.

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The list of projects has been returned successfully.
 403  |  The project is not public and the user that has been identified with the request is not member of the administrators or contributors group and therefore not allowed to access the project.
 404  |  The project identified by the given ID could not be found in the database or the project has been deleted.

#### Response

A full [[Project API response]] object.

````````````````````````````
{
    "id": 21,
    "name": "London Transport",
    "description": "",
    "isprivate": false,
    "everyone_contributes": true,
    "status": "active",
    "created_at": "2014-08-18T10:46:04.807Z",
    "contributiontypes": [
        {
            "id": 26,
            "name": "Tube Station",
            "description": "",
            "status": "active",
            "fields": [
                {
                    "id": 77,
                    "name": "Age",
                    "key": "age",
                    "fieldtype": "NumericField",
                    "description": "",
                    "status": "active",
                    "required": false,
                    "minval": null,
                    "maxval": null
                },
                {
                    "id": 75,
                    "name": "Name",
                    "key": "name",
                    "fieldtype": "TextField",
                    "description": "Name of the station",
                    "status": "active",
                    "required": true
                },
                {
                    "id": 76,
                    "name": "Lines",
                    "key": "lines",
                    "fieldtype": "LookupField",
                    "description": "Select the lines at this station",
                    "required": true,
                    "lookupvalues": [
                        {
                            "id": 20,
                            "name": "Victoria"
                        },
                        {
                            "id": 21,
                            "name": "Picadilly"
                        },
                        {
                            "id": 22,
                            "name": "Jubilee"
                        },
                        {
                            "id": 23,
                            "name": "Northern"
                        },
                        {
                            "id": 24,
                            "name": "Metropolitan"
                        },
                        {
                            "id": 25,
                            "name": "Circle"
                        }
                    ]
                }
            ]
        },
        {
            "id": 27,
            "name": "Bike rack",
            "description": "",
            "status": "active",
            "fields": [
                {
                    "id": 78,
                    "name": "Street",
                    "key": "street",
                    "fieldtype": "TextField",
                    "description": "The name of the street",
                    "status": "active",
                    "required": false
                },
                {
                    "id": 79,
                    "name": "ID",
                    "key": "id",
                    "fieldtype": "NumericField",
                    "description": "TfL ID",
                    "status": "active",
                    "required": true,
                    "minval": null,
                    "maxval": null
                },
                {
                    "id": 80,
                    "name": "Number of bikes",
                    "key": "number_of_bikes",
                    "fieldtype": "NumericField",
                    "description": "",
                    "status": "active",
                    "required": false,
                    "minval": null,
                    "maxval": null
                }
            ]
        }
    ],
    "data_groupings": [
        {
            "id": 30,
            "name": "Tube Stations",
            "description": "",
            "num_contributions": 1
        }
    ],
    "num_data_groupings": 1,
    "num_contributions": 5,
    "num_locations": 203,
    "user_contributions": 0,
    "is_admin": false,
    "can_contribute": true,
    "is_involved": true,
    "can_moderate": false
}
````````````````````````````