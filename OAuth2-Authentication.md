Oauth is a open standard to authorise third-party applications to access information in Community Maps. 

Developers need to register their application before getting started. Each registered application is assigned a unique Client ID and Client Secret. 

## Web application flow

This section describes how to use Oauth2 to sign requests from web sites.

### Redirect user to request authorisation for the web site

```
GET http://[your_host]/oauth2/authorize/
```

#### Parameters

Name            | Type     | Description
----------------|----------|-----------------------------------
`client_id`     | `string` | **Required** The Client ID that has been issued when you registered your application.
`redirect_url`  | `string` | **Required** The URL the user is being redirected to after authorisation.
`response_type` | `string` | **Required** Must be `token`

### Community Maps redirects back to your site

If the user authorises the application Community Maps redirects back to your site with a temporary token in the `code` parameter. Use the temporary token to request the actual access token from Community Maps. 

```
POST http://[your_host]/oauth2/access_token
```

#### Parameters

Name              | Type     | Description
------------------|----------|-----------------------------------
`grant_type`      | `string` | Must be `authorization_code`
`code`            | `string` | **Required.** The temporary `code` that has been sent to the client in the previous step.
`redirect_uri`    | `string` | **Required.** The URL in your app where the users are redirected to after authorisation.
`client_id`       | `string` | **Required.** The Client ID that has been issued when you registered your application.
`client_secret`   | `string` | **Required.** The Client Secret that has been issued when you registered your application.

#### Example response

```
{
    "access_token": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "token_type": "Bearer",
    "expires_in": 2591999,
    "scope": "read"
}
```

### Sign the request to the API

Using the access token your application can make requests to Community Maps on behalf of the user.

Sign the request by setting the `Authorization` header in the request.

```
Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

