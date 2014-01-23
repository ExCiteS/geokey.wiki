#### Response parameters

Parameter   | Type      | Description
------------|-----------|-------------------------------------------
id          | Integer   | A unique identifier for the view.
name        | String    | A name for the view.
description | String    | A detailed description of the nature of the view.
status      | Integer   | `0` – if active; `1` – if inactive
creator     | Object    | A [user object](Response-Object%3A-User) of the user who created the view. 
project     | Object    | The minified [project object](Response-Object%3A-Project) of the project this view is assigned to. 
featuretype | Object    | The minified [feature type object](Response-Object%3A-FeatureType) of the the feature type this view represents. 

#### Example

````````````````````````````
{
  "id": 66, 
  "name": "View name", 
  "description": "View description",
  "status": 0, 
  "created_at": "2014-01-23T12:30:48.231Z", 
  "creator": {
    "id": 391,
    "username": "eric", 
    "first_name": "Eric", 
    "last_name": "Cantona", 
    "email": "eric@cantona.fr"
  }, 
  "featuretype": {
    "id": 66,
    "name": "Feature type"
  },
  "project": {
    "id": 131,
    "name": "Project"
  }, 
}
````````````````````````````