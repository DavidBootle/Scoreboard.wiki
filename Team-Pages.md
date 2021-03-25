# Contents

| Title | Path | Method | Require Authentication | Require Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | GET | ✅ | ❌ |

This page contains information about the paths starting with `/team`. For information on how the user object is obtained and how authentication is verified, please see [Custom Middleware](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware).

All paths are passed through the [User Bundling](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#user-bundling) middleware.

Paths marked as requiring authentication are passed through the [Authentication](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#authentication) middleware.

# Pages

## Teams

| Title | Path | Method | Require Authentication | Require Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | GET | ✅ | ❌ |

#### Description
This path contains a list of the teams displayed on the scoreboard, organized by their team ids. It also contains buttons to management tools used to manage the teams on the scoreboard. The blue plus button on the top right of the teams list can be used to create a new team. In addition, each team has three buttons at the end of its row. In order from left to right, the buttons are: change score, edit team, delete team.

When deleting a team, the browser will send you multiple confirmation messages. To disable these confirmation messages, set the `confirm` query parameter to `false`. The Query Parameters for more information.

#### Query Parameters
| Name | Value Type | Default Value | Description |
|---|---|---|---|
| `confirm` | `bool` | `true` | Controls whether to enable confirmation messages for deleting a team. Any value other than `false` will result in the default value `true` being used. |

#### Logic
1. Gets confirmation variable from query parameters. If the query parameter is not set to `false`, then the value is set to `true`.
2. Get an list containing every team.
3. Render the html for the teams page behind the scenes.
4. Send the rendered html.

#### Possible Responses
| Method | Status Code | Status | Content |
|---|---|---|---|
| GET | 200 | OK | HTML for the requested page |