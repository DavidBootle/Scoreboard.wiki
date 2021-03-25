# Contents

1. [Getting The Attached User](#Getting-The-Attached-User)

This page contains information about custom middleware functions implemented in the app. A middleware function is a function that intercepts incoming requests and performs logic on them before sending them to their individual handlers. Some functions in this list are implemented for every request to the server, and some are only implemented for specific pages. In addition, some middleware is run before others. The order of the functions on this page reflects the run order of the middleware. For example, an incoming request is sent to the first function on this list, then the second, and so on. This order may be skipped for some paths that do not use certain middleware. For example, the authorization middleware is not run for pages that do not require authorization. The path handler is the final destination for any request and is always last in this order. Individual information about when a function is run and for what pages can be found under the individual function headings.

Some terms will be used on this page that may need explanation.
- "The request being released" means that the function finishes its interception of the request and inserts it back into the request queue to be processed by the next handler in the queue, whether that is more middleware or the path handler.

Please note that this page does not include information about default middleware such as logging and error catching. Only custom middleware will be covered.

# Getting The Attached User
#### Context
This function is run on all incoming requests, and is the first custom middleware executed.

#### Description
The purpose of this function is to bundle information about the user making the request into the request itself. In this case, user refers to a user object in the database. The function gets information about the user by looking for the authentication token included in the request and matching it to a user in the database. If it finds a matching user object in the database, it bundles that object into the request for use by future middleware and path handlers. If it does not find a matching user object, or if no authentication token is present, then it sets the user object in the request to `null`. If future methods reference "the user", then they are referring to the user object bundled by this middleware (referenced in the code as `req.user`). If future methods mention that the user is unauthenticated it means that the `req.user` object was set to `null` by this function.

#### Logic
1. The function gets the `AuthToken` cookie from the request's cookies.
2. If no authentication token is found in the cookies, then `req.user` is set to `null` and the middleware finishes.
3. If an authentication token *is* found, then the app searches the database for a user object with a matching authentication token.
4. If no matching user object is found, then `req.user` is set to `null` and the middleware finishes.
5. If a matching user object was found, then `req.user` is set to the matching user object, and the middleware finishes.

If an error occurs when running this function, then `req.user` is set to `null`, and the middleware finishes. This way if there is a problem with the server, its default state is to deny all requests, rather than allowing unauthorized traffic. If the application ever starts denying all requests as unauthenticated, even when proper authentication is given, it may be that there is an issue with this function.