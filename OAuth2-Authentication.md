Oauth is a open standard to authorise third-party applications to access information in Community Maps. 

Developers need to register their application before getting started. Each registered application is assigned a unique Client ID and Client Secret. 

## Web application flow

This section describes how to use Oauth2 to sign requests from web sites.

### Redirect user to request authorisation for the web site

```
GET http://[your_host]/oauth2/authorize/
```

