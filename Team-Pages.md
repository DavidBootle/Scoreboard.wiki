# Contents

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | [GET](#teams) | ✅ | ❌ |
| [New Team](#new-team) | `/teams/newteam` | [GET](#get) & [POST](#post) | ✅ | ❌ |
| [Remove Team](#remove-team) | `/teams/removeteam` | [POST](#remove-team) | ✅ | ❌ |

This page contains information about the paths starting with `/teams`. For information on how the user object is obtained and how authentication is verified, please see [Custom Middleware](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware).

All paths are passed through the [User Bundling](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#user-bundling) middleware.

Paths marked as requiring authentication are passed through the [Authentication](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#authentication) middleware.

For information about what rendering pages means, see [Rendering Pages](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Core-Concepts#rendering-pages)

# Pages

## Teams

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams]() | `/teams` | [GET]() | ✅ | ❌ |

#### Description

This path contains a list of the teams displayed on the scoreboard, organized by their team ids. It also contains management tools used to manage the teams on the scoreboard. The blue plus button on the top right of the teams list can be used to create a new team. In addition, each team has three buttons at the end of its row. In order from left to right, the buttons are: change score, edit team, and delete team.

When deleting a team, the browser will send you multiple confirmation messages. To disable these confirmation messages, set the confirm query parameter to false. See the Query Parameters section for more information.

#### Query Parameters
| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `confirm` | `bool` | ❌ | `true` | Controls whether to enable confirmation messages for deleting a team. Any value other than `false` will result in the default value `true` being used. |

#### Logic
1. Gets the confirmation variable from query parameters. If the query parameter is set to `false`, then the value is set to `false`. Otherwise, the value is set to `true`.
2. Get a list containing every team object from the database.
3. Render the code for the teams page behind the scenes.
4. Send the rendered html.

If an error occurs while executing this code, the page will instead render the error page and respond with a status of 500.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |

## New Team

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [New Team](#new-team) | `/teams/newteam` | [GET](#get) | ✅ | ❌ |
| [New Team](#new-team) | `/teams/newteam` | [POST](#post) | ✅ | ❌ |

### GET

#### Description

This page contains a form that can be used to create a new team. The form contains three inputs: `Team Name`, `Team ID`, and `Initial Score`. All three of these inputs have validation requirements. Upon submission, client-side javascript code will send the inputted data to `/teams/newteam` via POST and wait for the server's response. If the server sends back an error message, the client-side javascript will process it and display an alert based on the server's response. If the servers sends back a success message, the client-side javascript will display a success message. To see all the possible responses from the server, see the [POST](#post) path for New Team.
#### Logic
1. Render the code for the page.
2. Send the rendered html.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
### POST

#### Description

This path instructs the server to create a new team with the given parameters. If the instruction is successful, then the new team is added to the scoreboard and all client displays the scoreboard are instructed to refresh.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `name` | `String` | ✅ | N/A | The name of the new team |
| `id` | `String` | ✅ | N/A | The id of the new team |
| `score` | `String` | ✅ | N/A | The initial score of the new team |

#### Logic
1. Gets the request parameters from request body.
2. Validates parameters.
3. Connects to the database.
4. Checks for conflicting teams (teams with the same `id` as the new team).
5. If there are no conflicting teams, then attempts to add the new team to the database.
6. Checks to see if the new team was added.
7. If the team was added, sends 201 response.

The logic above describes the path during normal operation. See [Possible Responses](#possible-responses-2) for alternative responses.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 201 | CREATED | `{ "ok": true }` | The team was created successfully. |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | `name` and/or `id` and/or `score` were undefined. |
| POST | 400 | BAD_REQUEST | `One or more required parameters did not meet validation requirements.` | One or more of the following validation criteria was not met:<br><ul><li>`name`, `id`, and `score` must be at least 1 character</li><li>`name` is 40 characters or less</li><li>`name` matches pattern `^[A-Za-z0-9 \-_]+$`</li><li>`id` is exactly 3 characters</li><li>`id` matches pattern `^[0-9]*$`</li><li>`score` is less than 30 digits long</li><li>`score` matches pattern `^\-?[0-9]+$`</li><li>`score` is an integer</li></ul> |
| POST | 409 | CONFLICT | `{ "ok": false, "reason": "A team with the identifier {id} already exists", "errorCode": "team_exists" }` | The new team's identifier conflicted with an already existing team. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{ "ok": false, "reason": "Failed to insert team into database", "errorCode": "failed_insert" }` | The server attempted to create the team, but the operation was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{ "ok": false, "reason": "Database error", "errorCode": "database_error" }` | A fatal error occured when attempting to create the team. |

## Remove Team

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Remove Team](#remove-team) | `/teams/removeteam` | [POST](#remove-team) | ✅ | ❌ |

#### Description

This path instructs the server to delete the specified team. If the operation is successful, then clients who listen for scoreboard updates will be instructed to refresh.

#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `id` | `String` | ✅ | N/A | The id of the team to delete |

#### Logic
1. Gets arguments from message body.
2. Validates arguments.
3. Connects to database.
4. Attempts to delete the specified team.
5. Checks if the team was deleted.
6. If the team was deleted, update clients displaying the scoreboard and return a code 200.

The logic above describes the path during normal operation. See [Possible Responses](#possible-responses-3) for alternative responses.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 200 | OK | `{"ok":true}` | The team was deleted. |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | `id` was not sent as part of the message body. |
| POST | 400 | BAD_REQUEST | `One or more required parameters did not meet validation requirements.` | One of the following validation criteria was not met:<br><ul><li>`id` must be exactly 3 characters</li><li>`id` must match pattern `^[0-9]*$`</li></ul> |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"Failed to delete","errorCode":"failed_delete"}` | The app attempted to delete the team, but was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"Database error","errorCode":"database_error"}` | The app encountered a fatal error when interacting with the database. |
