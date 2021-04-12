# Authentication
This page covers the different types of authentication on the scoreboard.

See [User Bundling Middleware](https://github.com/TheWeirdSquid/Scoreboard/wiki/Custom-Middleware#user-bundling) to see how auth tokens are used to authenticate requests.

# Contents
- [User Authentication](#user-authentication)
  - [Generating a User Auth Token](#generating-a-user-auth-token)
  - [Cookies](#cookies)
  - [Authorization Header](#authorization-header)

# User Authentication
There are two ways to authenticate users: [cookies](#cookies) and the [authorization header](#authorization-header). Each method relies on an authorization token that represents the user. When a new authorization token is generated for a user, any old authorization tokens are invalidated. Authorization tokens are interchangeable between the two methods. This means that you can copy the token from your cookies and use it to make a request using the authorization header, or vice versa.

Note that the recommended way to authenticate is through the web interface. Manual authentication can open holes in your security. Using the web interface keeps the auth token in one place where it will automatically expire and is hard to get.

## Generating a User Auth Token
You can get a user auth token either by GET or POST.

Generating a user auth token using GET requires you to go to the path `/login` on the scoreboard, and sign in using your user credentials. If you log in successfully, the `AuthToken` cookie will be added to your cookies. The value of this cookie is your auth token.

Generating a user auth token using POST requires you to make a request to the path `/token` on the scoreboard. Use the [`Basic`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication#basic_authentication_scheme) authentication method to sign in using your user credentials. If you sign in successfully, the server will return your new token as the message body with status code 200.

If the status code is 200, then the contents of the message body will be your auth token. This information may be useful when creating automated systems to interact with the scoreboard.
 
## Cookies
The scoreboard checks each request for the `AuthToken` cookie. This cookie is set when you visit the `/login` page and sign in successfully, and is deleted when you visit the `/logoff` page.

## Authorization Header
The scoreboard also checks each request for an `Authorization` header. The header should be set in the form of typical `Bearer` authentication, or `Bearer [auth token]`.