# User Pages

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Users](#users) | `/users` | [GET](#users) | ✅ | ❌ |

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
1. Connect to the database
2. Get list of users
3. Render page template
4. Send rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |
