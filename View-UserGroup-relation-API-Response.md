#### Response parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
id          | Integer  | A unique identifier for the view.    
can_read     | Boolean | Indicates if users of this user group can read the view.
can_view     | Boolean | Indicates if users of this user group can view the view.
can_moderate | Boolean | Indicates if users of this user group can moderate the view.

#### Example

````````````````````````````
{
  "id": 66,
  "can_read": true,
  "can_view": true,
  "can_moderate": false
}
````````````````````````````