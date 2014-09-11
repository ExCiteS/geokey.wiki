* API endpoint: `/api/projects/`
* HTTP method: `GET`
* Authorisation: [[OAuth2 Authentication]]

#### Request URL parameters  

N/A

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The list of projects has been returned successfully.


#### Response

An array of minified [[Project API response]] objects.

```````````````````````````````
[
  {
    "id": 26,
    "name": "The project name", 
    "description": "A project description",
    "is_involved": true
  }
]
```````````````````````````````