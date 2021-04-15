# User Pages

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Users](#users) | `/users` | [GET](#users) | ✅ | ❌ |
| [New User](#new-user) | `/users/newuser` | [GET](#get) & [POST](#post) | ✅ | ❌ |

This page contains information about the paths starting with `/users`. For information on how the user object is obtained and how authentication is verified, please see Custom Middleware.

All paths are passed through the User Bundling middleware.

Paths marked as requiring authentication are passed through the Authentication middleware.

For information about what rendering pages means, see Rendering Pages.

## Users

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Users](#users) | `/users` | [GET](#users) | ✅ | ❌ |

#### Description

This page contains tools for managing user accounts. It has a list of the current users and tools for creating new users, logging out of the current user account, changing the password of the current user account, and deleting the current user account. In addition, if the current user account is the master user, tools are available for logging out any user, resetting any user password, and deleting any user account.
#### Logic
1. Connect to database
2. Get users from database
3. Render page template
4. Send rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |

## New User

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [New User](#new-user) | `/users/newuser` | [GET](#get) | ✅ | ❌ |
| [New User](#new-user) | `/users/newuser` | [POST](#post) | ✅ | ❌ |

### GET

#### Description

This page contains a form for adding new user accounts. When the form is submitted, a POST request is sent to `/users/newuser`.
#### Logic
1. Renders page template
2. Sends rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
### POST

#### Description

This path instructs the server to create a new user. The `password` parameter is stored in the database using one way encryption techniques for security. If the operation is successful, then all clients are instructed to reload the users list.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `username` | `String` | ✅ | N/A | The username of the new user |
| `password` | `String` | ✅ | N/A | The password of the new user |

#### Logic
1. Loads parameters from message body
2. Validates parameters
3. Connects to the database
4. Create the user
5. Send response
6. Update clients

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 201 | CREATED | `{"ok":true}` | The user was created |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 409 | CONFLICT | `{"ok": false, "reason": "A user with the username {username} already exists", "errorCode": "user_exists"}` | The new user conflicted with an already existing user. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"Failed to insert user into database","errorCode":"failed_insert"}` | The server attempted to create the user but was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"Database error","errorCode":"database_error"}` | A fatal error occurred when attempting to create the user. |
