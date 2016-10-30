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

On success this returns the user object. An email with a verification link will also be sent.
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
Redirects to the OAuth Provider and back, then calls a function called `booki_login` on `window.opener`. In other words this login window should be opened in a popup.
e.g. `window.open("https://booki.me/v1/auth/google/login", "Booki Login", "width=500,height=500");`
