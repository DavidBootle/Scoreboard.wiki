# Contents

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | GET | ✅ | ❌ |
| [New Team](#new-team) | `/teams/newteam` | GET\|POST | ✅ | ❌ |

This page contains information about the paths starting with `/team`. For information on how the user object is obtained and how authentication is verified, please see [Custom Middleware](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware).

All paths are passed through the [User Bundling](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#user-bundling) middleware.

Paths marked as requiring authentication are passed through the [Authentication](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Custom-Middleware#authentication) middleware.

For information about what rendering pages means, see [Rendering Pages](https://github.com/PSASchool/PreCDC-Scoreboard-Node/wiki/Core-Concepts#rendering-pages)

# Pages

## Teams

| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [Teams](#teams) | `/teams` | GET | ✅ | ❌ |

#### Description
This path contains a list of the teams displayed on the scoreboard, organized by their team ids. It also contains management tools used to manage the teams on the scoreboard. The blue plus button on the top right of the teams list can be used to create a new team. In addition, each team has three buttons at the end of its row. In order from left to right, the buttons are: change score, edit team, and delete team.

When deleting a team, the browser will send you multiple confirmation messages. To disable these confirmation messages, set the `confirm` query parameter to `false`. See the Query Parameters section for more information.

#### Query Parameters
| Name | Value Type | Default Value | Description |
|---|---|---|---|
| `confirm` | `bool` | `true` | Controls whether to enable confirmation messages for deleting a team. Any value other than `false` will result in the default value `true` being used. |

#### Logic
1. Gets the confirmation variable from query parameters. If the query parameter is not set to `false`, then the value is set to `true`. Otherwise, the value is to `false`.
2. Get a list containing every team object from the database.
3. Render the code for the teams page behind the scenes.
4. Send the rendered html.

#### Possible Responses
| Method | Status Code | Status | Content |
|---|---|---|---|
| GET | 200 | OK | HTML for the requested page |

## New Team
| Title | Path | Method | Requires Authentication | Requires Master Authentication |
|---|---|---|---|---|
| [New Team](#new-team) | `/teams/newteam` | GET\|POST | ✅ | ❌ |