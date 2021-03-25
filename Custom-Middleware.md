# Contents

1. [User Bundling](#User-Bundling)
2. [Authentication](#Authentication)
3. [Master User Authentication](#Master-User-Authentication)

This page contains information about custom middleware functions implemented in the app. A middleware function is a function that intercepts incoming requests and performs logic on them before forwarding them to the next handler in the queue.

Some functions in this list are implemented for every request to the server, and some are only implemented for specific pages. In addition, some middleware is run before others. The order of the functions on this page reflects the run order of the middleware. This order is called the handler queue.

For example, an incoming request is sent to the first function on this list, then the second, and so on. This order may be skipped for some paths that do not use certain middleware. For example, the authorization middleware is not run for pages that do not require authorization.

The path handler is the final destination for any request and is always last in the handler queue.

Individual information about when a function is run and for what pages can be found under the individual function headings.

Some terms will be used on this page that may need explanation.
- "The request being forwarded" means that the function finishes its interception of the request and sends it to the next handler in the queue.

Please note that this page does not include information about default middleware such as logging and error catching. Only custom middleware will be covered.

# User Bundling
#### Context
This function is run on all incoming requests, and is the first custom middleware executed.

#### Description
The purpose of this function is to bundle information about the user making the request into the request itself. In this case, user refers to a user object in the database. The function gets information about the user by looking for the authentication token included in the request and matching it to a user in the database. If it finds a matching user object in the database, it bundles that object into the request for use by future middleware and path handlers. If it does not find a matching user object, or if no authentication token is present, then it sets the user object in the request to `null`. If future methods reference "the user", then they are referring to the user object bundled by this middleware (referenced in the code as `req.user`). If future methods mention that the user is unauthenticated it means that the `req.user` object was set to `null` by this function.

#### Logic
1. The function gets the `AuthToken` cookie from the request's cookies.
2. If no authentication token is found in the cookies, then `req.user` is set to `null` and the middleware releases the request.
3. If an authentication token *is* found, then the app searches the database for a user object with a matching authentication token.
4. If no matching user object is found, then `req.user` is set to `null` and the middleware releases the request.
5. If a matching user object was found, then `req.user` is set to the matching user object, and the middleware releases the request.

If an error occurs when running this function, then `req.user` is set to `null`, and the middleware releases the request. This way if there is a problem with the server, its default state is to deny all requests, rather than allowing unauthorized traffic. If the application ever starts denying all requests as unauthenticated, even when proper authentication is given, it may be that there is an issue with this function.

# Authentication

#### Context
This function is run on any paths that require authorization, marked in the code with `requireAuth`. In the documentation, any path marked with "AUTHENTICATION REQUIRED" or "MASTER AUTHENTICATION REQUIRED" is run through this function.

#### Description
The purpose of this function is make sure that the user is authenticated before allowing the request to proceed to the path handler. That way, unauthenticated requests sent to paths that require authorization will be separated from the protected code.

The function checks whether the bundled user object is set to `null`. (See [User Bundling](#User-Bundling)). If it isn't, then the user is authenticated, and the middleware releases the request to continue to the path handler. If it is, then the user is not authenticated, and a response is sent. The middleware doesn't release the request, and the request is never sent to the path handler. If the request was made with GET then the user is sent to the login page, and if the the request was made with POST, then an error message is sent.

#### Logic
1. If `req.user` is not `null`, the middleware releases the request.
2. If `req.user` is `null` and the request was made with GET, then a redirect to the login page is sent instead. The `to` query parameter of the login page is set to the request's original url so that if the user then logs in, they will be sent to the page they were originally trying to access. See the possible responses section for more detailed information.
3. If `req.user` is `null` and the request was made with POST, a 401 (Unauthorized) response is sent with an error message. See the possible responses section for more detailed information.

#### Possible Responses
| Method | Status Code | Status | Content |
|---|---|---|---|
| GET | 302 | Temporary Redirect | `/login?to=${req.originalUrl}` |
| POST | 401 | Unauthorized | `Invalid authorization token` |

# Master User Authentication

#### Context
This function is run on any paths that require master authentication, marked in the code with `requireMasterAuth`. In the documentation, any path marked "MASTER AUTHENTICATION REQUIRED" is run through this function after being run through the regular authorization function.

#### Description
The purpose of this function is to make sure that the user attempting to access the page is the master user before allowing the request to proceed to the path handler. That way, unauthenticated requests sent to paths that require master authorization will be separated from the protected code.

For this function, the bundled user object cannot be `null` because if it had been, it would have been blocked by [Authorization](#Authorization), preventing it from reaching this function. Therefore, we can evaluate the user object with the guarantee that it is a valid user object. This function checks to see if the bundled user object's account type is `master`. If it is, then the request is forwarded to the next handler in the queue. If it isn't then an error message is sent as a response and the request is not forwarded to the next handler in the queue.

#### Logic
1. If `req.user.accountType` is `master`, then the middleware forwards the request to the next handler in the queue.
2. If `req.user.accountType` is not `master`, then an error code is sent. See the possible responses section for more detailed information.

#### Possible Responses
| Method | Status Code | Status | Content |
|---|---|---|---|
| ANY | 403 | Forbidden | `Must be master user to access this page.` |