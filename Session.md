# Session Management
The default session mechanism that ASP.NETCore uses, identifies the session from the client request by reading the session Identifier from the HttpContext.Request Cookies section. When a new session is created Server responds back to the client a specific cookie with the SessionId. This session cookie is later read by server at each request and identifies the session. 
Again the solution is to create a custom Session Middleware which identifies the session by reading the authentication ticket which is sent from client to Server at each request in URL query string.

So this custom SessionMiddleware gets from query string the authentication ticket, read its contexts and identifies from the Principals of the ticket the appropriate SessionKey. If this key does not exists this means is new one so it creates the session, otherwise identifies from sessions list the one with appropriate key.

Therefore we have to create our custom SessionMiddleware plus we have to create SessionMiddlewareExtension methods for this         CustomSessionMiddleware which will help us to configure this in the Startup.cs configuration.
