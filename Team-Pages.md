# Contents

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | [GET](#teams) | ✅ | ❌ |
| [New Team](#new-team) | `/teams/newteam` | [GET](#get) & [POST](#post) | ✅ | ❌ |

This page contains information about the paths starting with `/team`. For information on how the user object is obtained and how authentication is verified, please see [Custom Middleware](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware).

All paths are passed through the [User Bundling](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#user-bundling) middleware.

Paths marked as requiring authentication are passed through the [Authentication](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#authentication) middleware.

For information about what rendering pages means, see [Rendering Pages](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Core-Concepts#rendering-pages)

# Pages

## Teams

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | [GET](#teams) | ✅ | ❌ |

#### Description
This path contains a list of the teams displayed on the scoreboard, organized by their team ids. It also contains management tools used to manage the teams on the scoreboard. The blue plus button on the top right of the teams list can be used to create a new team. In addition, each team has three buttons at the end of its row. In order from left to right, the buttons are: change score, edit team, and delete team.

When deleting a team, the browser will send you multiple confirmation messages. To disable these confirmation messages, set the `confirm` query parameter to `false`. See the [Query Parameters](#query-parameters) section for more information.

#### Query Parameters
| Name | Value Type | Default Value | Description |
|---|---|---|---|
| `confirm` | `bool` | `true` | Controls whether to enable confirmation messages for deleting a team. Any value other than `false` will result in the default value `true` being used. |

#### Logic
1. Gets the confirmation variable from query parameters. If the query parameter is not set to `false`, then the value is set to `true`. Otherwise, the value is to `false`.
2. Get a list containing every team object from the database.
3. Render the code for the teams page behind the scenes.
4. Send the rendered html.

If an error occurs while executing this code, the page will instead render the error page and respond with a status of 500.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | HTML for the requested page | Normal operation |
| GET | 500 | Internal Server Error | Error page | An error occurs when loading team data |

## Teams 2

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams]() | `/teams` | [GET]() | ✅ | ❌ |

#### Description

The description for the path goes here.

#### Query Parameters
| Name | Value Type | Required | Default Value | Description |
|---|---|---|---|---|
| `confirm` | `bool` | ❌ | `true` | Controls whether to enable confirmation messages for deleting a team. Any value other than `false` will result in the default value `true` being used. |

#### Logic
0. Gets the confirmation variable from query parameters. If the query parameter is not set to `false`, then the value is set to `true`. Otherwise, the value is to `false`.
1. Get a list containing every team object from the database.
2. Render the code for the teams page behind the scenes.
3. Send the rendered html.

If an error occurs while executing this code, the page will instead render the error page and respond with a status of 500.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | HTML for the requested page | Normal operation |
| GET | 500 | INTERNAL_SERVER_ERROR | Error page | An error occurs when loading team data |


## New Team
| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [New Team](#new-team) | `/teams/newteam` | [GET](#get) | ✅ | ❌ |
| [New Team](#new-team) | `/teams/newteam` | [POST](#post) | ✅ | ❌ |

### GET

#### Description
This page contains a form that can be used to create a new team. The form contains three inputs: `Team Name`, `Team ID`, and `Initial Score`. All three of these inputs have validation requirements. Upon submission, client-side javascript code will send the inputted data to `/teams/newteam` via POST and wait for the server's response. If the server sends back an error message, the client-side javascript will process it and display an alert based on the server's response. If the servers sends back a success message, the client-side javascript will display a success message. To see all the possible responses from the server, see the [POST](#post) path for New Team.

#### Possible Responses
| Method | Status Code | Status | Content | Context |
|---|---|---|---|---|
| GET | 200 | OK | HTML for the requested page | Normal operation |

### POST

#### Description
This path instructs the server to create a new team on the scoreboard. If the action is successful, then the team is added to the database and a `scoreboard-update` event is sent to all listening clients, updating the scoreboard globally.

#### Request Parameters
This path only accepts JSON data. When sending a request, the `Content-Type` header must be set to `application/json`, and the request body must be a JSON string that contains all the parameters listed below.

| Name | Value Type | Required |
|---|---|---|
| `name` | `String` | ✅ |
| `id` | `String` | ✅ |
| `score` | `String` | ✅ |