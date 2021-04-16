# User Pages

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Users](#users) | `/users` | [GET](#users) | ✅ | ❌ |
| [New User](#new-user) | `/users/newuser` | [GET](#get) & [POST](#post) | ✅ | ❌ |
| [Delete User](#delete-user) | `/users/deleteuser` | [POST](#delete-user) | ✅ | ❌ |
| [Change User Password](#change-user-password) | `/users/changepassword` | [GET](#get-1) & [POST](#post-1) | ✅ | ❌ |
| [Logout User](#logout-user) | `/users/master/logoutuser` | [GET](#get-2) & [POST](#post-2) | ✅ | ✅ |
| [Master Change Password](#master-change-password) | `/users/master/changepassword` | [GET](#master-change-password) | ✅ | ✅ |
| [Master Delete User](#master-delete-user) | `/users/master/deleteuser` | [GET](#master-delete-user) | ✅ | ✅ |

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
| [New User](#new-user) | `/users/newteam` | [GET](#get) | ✅ | ❌ |
| [New User](#new-user) | `/users/newteam` | [POST](#post) | ✅ | ❌ |

### GET

#### Description

This page contains a form for adding new user accounts. When the form is submitted, a POST request is sent to `/users/newuser`.
#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
### POST

#### Description

This path instructs the server to create a new user. The password parameter is stored in the database using one way encryption techniques for security. If the operation is successful, then all clients are instructed to reload the users list.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `username` | `String` | ✅ | N/A | The username of the new user. |
| `password` | `String` | ✅ | N/A | The password of the new user. |

#### Logic
1. Load parameters from request body
2. Validate parameters
3. Encrypt password
4. Connect to database
5. Check for conflicting users
6. Insert new user into database
7. Verify that user was created
8. Send response
9. Update clients

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 201 | CREATED | `ok` | The new user was created |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 409 | CONFLICT | `A user with the username {username} already exists` | The new user conflicted with an already existing user. |
| POST | 500 | INTERNAL_SERVER_ERROR | `Failed to insert user into database` | The server attempted to create the user but was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `Database error` | A fatal error occurred when attempting to create the user. |

## Delete User

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Delete User](#delete-user) | `/users/deleteuser` | [POST](#delete-user) | ✅ | ❌ |

#### Description

Instructs the server to delete a user. When called by a normal user, the request will be denied if the user set to be deleted is not the user making the request. Only the master user can delete users other than itself. No user can delete the master user. If the operation is successful, then the server instructs clients to reload the user list. The user being deleted will also be signed out of all connected clients.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `username` | `String` | ✅ | N/A | The username of the user to delete. |

#### Logic
1. Loads parameters from request body
2. Validates parameters
3. Checks to make sure user making the request has permission to delete the targeted user
4. Connects to database
5. Verifies targeted user exists
6. Verifies targeted user is not the master user
7. Removes the user from the database
8. Verifies that the user was deleted
9. Updates clients
10. Logs off deleted user
11. Sends response

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 200 | OK | `ok` | User {username} was removed. |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 403 | FORBIDDEN | `Cannot delete another user.` | The user making the request tried to delete a user other than themself. |
| POST | 403 | FORBIDDEN | `Cannot delete the master user.` | The targeted user was the master user, which cannot be deleted. |
| POST | 404 | NOT_FOUND | `User does not exist` | The user does not exist. |
| POST | 500 | INTERNAL_SERVER_ERROR | `Failed to delete.` | The server attempted to delete the user but was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `Database error` | A fatal error occurred when attempting to delete the user. |

## Change User Password

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Change User Password](#change-user-password) | `/users/changepassword` | [GET](#get-1) | ✅ | ❌ |
| [Change User Password](#change-user-password) | `/users/changepassword` | [POST](#post-1) | ✅ | ❌ |

### GET

#### Description

A form that allows you change your password. Upon submission, a post request is sent to `/users/changepassword`.
#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
### POST

#### Description

Instructs the server to change the password of a user. Normal users can only change their own password; attempting to change someone else's results in a 403 error. The master user can change the password of any other user. The master user's password cannot be changed.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `username` | `String` | ✅ | N/A | The username of the user who's password should be changed |
| `password` | `String` | ✅ | N/A | The new password of the user, in plaintext. |

#### Logic
1. Loads parameters from request body
2. Validates parameters
3. Verifies that the user is not attempting to change another user's password
4. Verifies that the user is not attempting to change the master user's password
5. Connects to database
6. Encrypts password
7. Updates user
8. Verifies that the user was updated
9. Sends response

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 200 | OK | `ok` | The server updated the user's password. |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 403 | FORBIDDEN | `Cannot change the password of another user.` | An attempt was made to change the password of another user. |
| POST | 403 | FORBIDDEN | `Cannot change the password of the master user.` | An attempt was made to change the password of the master user. |
| POST | 404 | NOT_FOUND | `No user found.` | No user with the given username was found in the database. |
| POST | 500 | INTERNAL_SERVER_ERROR | `Database error` | A fatal error occurred when attempting to update the user's password. |

## Logout User

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Logout User](#logout-user) | `/users/master/logoutuser` | [GET](#get-2) | ✅ | ✅ |
| [Logout User](#logout-user) | `/users/master/logoutuser` | [POST](#post-2) | ✅ | ✅ |

### GET

#### Description

This page contains a user selector and a button. It is used to log out a user. This page is only available to the master user. Upon submission, a POST request is sent to `/users/master/logoutuser`.
#### Logic
1. Connects to database
2. Gets user list from database
3. Renders page tepmlate
4. Sends rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |
### POST

#### Description

This path instructs the server to force log out a user. It can only be accessed by the master user.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `username` | `String` | ✅ | N/A | The username of the user to log out. |

#### Logic
1. Loads parameters from request body
2. Validates parameters
3. Connects to database
4. Unsets user's auth token
5. Sends logout to user's clients
6. Sends response

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 200 | OK | `ok` | The user was logged out |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 404 | NOT_FOUND | `User does not exist` | The user does not exist. |
| POST | 500 | INTERNAL_SERVER_ERROR | `Database error` | A fatal error occurred when attempting to logging out the user. |

## Master Change Password

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Master Change Password](#master-change-password) | `/users/master/changepassword` | [GET](#master-change-password) | ✅ | ✅ |

#### Description

This page can be used by the master user to change the password of any other user. When the form is submitted, it sends a POST request to `/users/changepassword`.
#### Logic
1. Connects to the database
2. Gets list of users
3. Renders page template
4. Sends rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |

## Master Delete User

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Master Delete User](#master-delete-user) | `/users/master/deleteuser` | [GET](#master-delete-user) | ✅ | ✅ |

#### Description

This page can be used by the master user to delete any other user.
#### Logic
1. Connects to the database
2. Gets list of users
3. Renders page template
4. Sends rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |
