* API endpoint: `/api/projects`
* HTTP method: `GET`
* Authorisation: OAuth2

#### Request URL parameters  

N/A

#### Request body parameters

N/A 

#### Response codes

Code  |  Reason
------|-----------------------------------------
 200  |  The list of projects has been returned successfully.


#### Response

An array of [[Project API response]] objects.

```````````````````````````````
[
  {
    "id": 26,
    "status": "active", 
    "name": "The project name", 
    "description": "A project description", 
    "created_at": "2014-01-14T14:05:51.349Z", 
    "isprivate": false,
    "everyonecontributes": true, 
    "views": [
      {
        "id": 3,
        "name": "View name",
        "description": "View description",
        "status": "active"
        "created_at": "2014-03-13T15:42:31.982Z"
      }
    ]
  }
]
```````````````````````````````