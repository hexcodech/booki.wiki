Authentication is possible with
* [Local Authentication](#local-authentication)
* Facebook
* Twitter
* Google

## Local Authentication
### Local Registration
URL: `/v1/register`

Method: **POST**

* `first_name` : The users first name. This will be the display name.
* `email` : The users email
* `preferredLocale` (optional) : This users language. By default the requests settings will be read.

On success this returns the user object and sends an email with the verification link.
On failure, an error object is returned.

### Local Mail Verification
URL `/v1/verify-email`

Method: **GET**

* `email` : The users email
* `mailVerificationCode` : The verification code
* `password` : The desired password [Min: 8, Max: 255]

Returns `{success: true}` on a success and an error object on failure.

### Local Login
URL: `/v1/auth/local/login`

Method: **POST**

Parameters:
* `username` : The users email
* `password` : The users password

## Facebook, Twitter, Google
URL: `/v1/auth/{facebook|twitter|google}/login`

Method: **GET***

Parameters: None

## Retrieve AuthToken
All Authentication Methods will call a function called `booki_login` on `window.opener`. In other words, a login window should be opened.
e.g. `window.open("https://booki.me/v1/auth/google/login", "Booki Login", "width=500,height=500");`

The function `booki_login` should accept one argument. This argument will look somewhat like
`{success: true, authToken: '000000000', error: null}`