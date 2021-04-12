# Contents

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | [GET](#teams) | ✅ | ❌ |
| [New Team](#new-team) | `/teams/newteam` | [GET](#get) & [POST](#post) | ✅ | ❌ |
| [Remove Team](#remove-team) | `/teams/removeteam` | [POST](#remove-team) | ✅ | ❌ |
| [Edit Team](#edit-team) | `/teams/editteam` | [GET](#get-1) & [POST](#post-1) | ✅ | ❌ |
| [Change Team Score](#change-team-score) | `/teams/changescore` | [GET](#get-2) & [POST](#post-2) | ✅ | ❌ |

This page contains information about the paths starting with `/teams`. For information on how the user object is obtained and how authentication is verified, please see [Custom Middleware](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware).

All paths are passed through the [User Bundling](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#user-bundling) middleware.

Paths marked as requiring authentication are passed through the [Authentication](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#authentication) middleware.

For information about what rendering pages means, see [Rendering Pages](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Core-Concepts#rendering-pages).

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

## Edit Team

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Edit Team](#edit-team) | `/teams/editteam` | [GET](#get-1) | ✅ | ❌ |
| [Edit Team](#edit-team) | `/teams/editteam` | [POST](#get-1) | ✅ | ❌ |

### GET

#### Description

This page contains a form that can be used to change information about a team. The page sends the data entered in the form to `/teams/editteam` via POST.
#### Query Parameters
| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `id` | `String` | ✅ | N/A | The ID of the team to edit. |

#### Logic
1. Reads query parameters from the url string.
2. Validates parameters.
3. Connects to database.
4. Finds matching team.
5. Renders page template.
6. Sends rendered html.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| GET | 400 | BAD_REQUEST | `One or more required parameters did not meet validation requirements.` | One of the following validation criteria was not met:<br><ul><li>`id` must be exactly 3 characters.</li><li>`id` must match pattern `^[0-9]*$`.</li></ul> |
| GET | 404 | NOT_FOUND | `Team with identifier "${id}" doesn't exist.` | The requested team does not exist. |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |
### POST

#### Description

This path instructs the server to update the name and id of a team in the database. Neither the name or id actually have to change, but the server will overwrite whatever values are currently in the database with the new values. If the operation is successful, the server will instruct all connected clients to refresh their scoreboards in order to display the new values.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `name` | `String` | ✅ | N/A | The new name of the team (can be the same). |
| `id` | `String` | ✅ | N/A | The new id of the team (can be the same). |
| `oldId` | `String` | ✅ | N/A | The current id of the team. |

#### Logic
1. Loads parameters from message body.
2. Validates parameters.
3. Connects to the database.
4. Checks for conflicting teams.
5. Updates team information.
6. Sends response.
7. Updates clients with new information.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 200 | OK | `{"ok":true}` | The team was changed successfully. |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 400 | BAD_REQUEST | `One or more required parameters did not meet validation requirements.` | One of the following validation criteria was not met:<br><ul><li>`name` must have at least 1 character.</li><li>`id` must have at least 1 character.</li><li>`oldId` must have at least 1 character.</li><li>`name` must be less than 40 characters long.</li><li>`name` must match pattern `^[A-Za-z0-9 \-_]+$`.</li><li>`id` must be exactly 3 characters long.</li><li>`id` must match pattern `^[0-9]*$`.</li></ul> |
| POST | 409 | CONFLICT | `{"ok":false,"reason":"ID in use","errorCode':"TEAM_CONFLICTS"}` | The new id conflicted with an already existing team. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"No team was updated","errorCode":"FAILED_UPDATE"}` | The server attempted to update the team but was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"Database error","errorCode":"DATABASE_ERROR"}` | A fatal error occured when attempting to modify the team. |

## Change Team Score

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Change Team Score](#change-team-score) | `/teams/changescore` | [GET](#get-2) | ✅ | ❌ |
| [Change Team Score](#change-team-score) | `/teams/changescore` | [POST](#post-2) | ✅ | ❌ |

### GET

#### Description

This page contains a form that allows you to change the score of team. On the page, you can select a team from a list, then set their score. Submitting the form sends a POST request to `/teams/changescore`. By setting the optional query parameter `id`, you can specify what team information should be displayed when the page loads.
#### Query Parameters
| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `id` | `String` | ❌ | `N/A` | The id of the team to display upon loading the page. Defaults to the team with the lowest id. |

#### Logic
1. Load parameters from url
2. Connect to the database
3. Get list of teams.
4. Render page template
5. Send rendered html

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | Requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | Database error |
### POST

#### Description

This path instructs the server to change the score of a team. If the operation is successful, the server instructs all clients to refresh the scoreboard.
#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `id` | `String` | ✅ | N/A | The ID of the team. |
| `score` | `Int` | ✅ | N/A | The new score of the team (can be the same). |

#### Logic
1. Loads parameters from request body
2. Validates parameters
3. Connects to database
4. Updates the team's score
5. Sends response
6. Instructs clients to refresh

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| POST | 200 | OK | `{"ok":true}` | The server updated the team score. |
| POST | 400 | BAD_REQUEST | `One or more required parameters are missing.` | A required parameter was not sent as part of the message body. |
| POST | 400 | BAD_REQUEST | `One or more required parameters did not meet validation requirements.` | One of the following validation criteria was not met:<br><ul><li>`score` must be at least 1 digit.</li><li>`id` must be exactly 3 characters.</li><li>`id` must match pattern `^[0-9]*$`.</li><li>`score` must be at most 30 characters.</li><li>`score` must match pattern `^\-?[0-9]+$`.</li><li>`score` must be an integer.</li></ul> |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"No team with that ID","errorCode":"FAILED_UPDATE"}` | The server attempted to change the team's score but was unsuccessful. |
| POST | 500 | INTERNAL_SERVER_ERROR | `{"ok":false,"reason":"Database error","errorCode":"DATABASE_ERROR"}` | A fatal error occurred when attempting to modify team information. |
