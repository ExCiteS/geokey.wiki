#### Response parameters

Parameter   | Type     | Description
------------|----------|--------------------------------------
id          | Integer  | A unique identifier for the application.    
name        | String   | The name of the application.
description | String   | The detailed description of the nature of the application.
download_url |  String   | The download url or url of the home page to the application.
redirect_url |  String   | The url a client is redirected to after successful authorisation.


#### Example

`````````````````
{
    "id": 21,
    "name": "Application name",
    "description": "Application description",
    "download_url": "http://example.com",
    "redirect_url": "http://example.com/app"
}
`````````````````