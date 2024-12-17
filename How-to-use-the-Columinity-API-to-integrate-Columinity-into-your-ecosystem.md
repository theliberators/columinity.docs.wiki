_The Columinity API (Beta) is only available for select customers on our "Enterprise"-tier. If you are on this tier and wish to use our API, please contact us for more information_

# Limitations 

- Rate limits apply (typically 30 calls per minute). Please ensure your client can handle a 'TooManyRequests' response and pause operations for a minute.
- This API is in beta. If you experience bugs or other issues, please let us know.
- Use of the API is monitored. Abuse will result in a ban.

# Authenticating with the Columinity API
The Columinity API uses OAuth for authentication. The high-level flow is as follows:

1. Retrieve your personal ConsumerKey / ConsumerSecret pair for your account in Columinity from your profile ("My Account").
2. POST ConsumerKey / ConsumerSecret pair to /token endpoint
3. On success, receive an access token (JWT) that is valid for 12 hours
4. On failure, receive a BadRequest
5. Use the access access token on subsequent calls until it expires

An API session is inherently tied to a user account in Columinity. This means any actions performed under it have the same permissions as the account. Additionally, actions performed through the API are logged to the account.

## Retrieving access token
To authenticate with the Columinity API, POST your ConsumerKey and ConsumerSecret to our https://externalapi.columinity.com/token as shown below:

```
POST /token HTTP/1.1
Host: https://externalapi.columinity.com
Content-Type: application/json
Accept: application/json

{ "ConsumerKey": "[ConsumerKey]", "ConsumerSecret": "[ConsumerSecret]" }
```

This returns a JSON web token with your access token:

```
{
    "access_token": "[accesstoken]",
    "expires_in": "2024-12-18T11:43:56Z"
}
```

Retain the value stored in access_token and pass it along in an "Authorization"-header for subsequent requests to the other endpoints of the Columinity API. The access_token will be valid until the date specified in "expires_in", when a new token must be requested.

## Retrieving Coaching Centers

## Retrieving Organizations


# Security Recommendations

- Never share the ConsumerKey / ConsumerSecret pair publicly. Instead, store it in a secure Password Vault. If the pair or part of it was accidentally shared, request a new pair from your profile ("My Account").
- 




