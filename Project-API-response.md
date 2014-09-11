#### Response parameters

Parameter   | Type      | Description                         | Compact object | Complete object
------------|-----------|-------------------------------------|----------------|----------------
id          | integer   |  A unique identifier for a project. | ✔              | ✔   
name        | String    |  The name of the project.           | ✔              | ✔   
description | String    |  Optional. The detailed description of the nature of the project. | ✔              | ✔ 
created_at  | Timestamp |  Date and time, when the project was created. | ✔              |  
isprivate   | Boolean   |  Indicates if the project is a private project. | ✔              |  
is_admin    | Boolean   |  Indicates if the requesting user is admin of the project. | ✔              | 
is_involved | Boolean   |  Indicates if the requesting user is involved in the project, i.e. she is either admin or member of one of the user groups assigned to the project. | ✔              | ✔
can_contribute | Boolean   | Indicates if the requesting user can contribute to the project. | ✔              | 
can_moderate  | Boolean   | Indicates if the requesting user can moderate data in the project. | ✔              | 
num_maps   | Integer   | The number of views the requesting user is allowed to access.| ✔              | 
num_contributions | Integer   | The overall number of locations available for new contributions to the project. | ✔              | 
num_contributions | Integer   | The overall number of observations contributed to the project. | ✔              | 
user_contributions | Integer   | The number of observations the user signed with the request has contributed to the project. | ✔              | 
data_groupings       | Array     | A list of [[Map API Response]] objects assigned to this project. | ✔              | 
categories | Array | A list of [[Contribution Type API Response]] objects assigned to the project | ✔              | 

#### Example

````````````````````````````
{
    "id": 21,
    "name": "London Transport",
    "description": "",
    "isprivate": false,
    "everyone_contributes": true,
    "status": "active",
    "created_at": "2014-08-18T10:46:04.807Z",
    "categories": [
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
    "data_views": [
        {
            "id": 30,
            "name": "Tube Stations",
            "description": "",
            "num_contributions": 1
        }
    ],
    "num_data_views": 1,
    "num_contributions": 5,
    "num_locations": 203,
    "user_contributions": 0,
    "is_admin": false,
    "can_contribute": true,
    "is_involved": true,
    "can_moderate": false
}
````````````````````````````