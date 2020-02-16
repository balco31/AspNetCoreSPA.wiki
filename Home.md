# AspNet Cookie Authentication without cookie

## The case
There was a need from a customer to create an asp.netcore Application with MVC which will be able to react as a SPA (single page application) but without the usage of an existent SPA JS framework such as Angular. The reason about this was to take the advantages of an MVC application (such as the creation of server side views, the session managemenent etc) but also to have the feeling of a single page application where our web page is downloaded once from the server and the rest of our pages our downloaded async as Partials and be rendered into a specific place holder of base web page.

## Authentication
However Some Issues have been raised during the investigation. One of them was the default Cookies Based authentication mechanism of an asp.netcore MVC app. This authentication is working with a cookie which is stored in the client browser and is unique across all the tabs of the browser, which means that we in all the tabs of the browser we will have the same authenticated user which is beyond of our customer needs. The Actual customer need was the ability to have different client logins per browser tab. See The [Authentication Page](https://github.com/balco31/AspNetCoreSPA/wiki/Authentication) for more information.

## Session 
Another problem that have been faced was the Session Management. Aspnet core session is strongly coupled with authenticated user identified by the cookie authentication ticket. Session is realy great to have in an application because there you can store important data about the authenticated client and sesson relies in the server for any client request without needing info to be requested again from the backend services. Check this page: [Session Management](https://github.com/balco31/AspNetCoreSPA/wiki/Session) for the solution.

## Routing 
Another problem was the routing of out application. MVC has its own routing mechanism but in our case will not be used because routing should be performed from the client side (ie Javascript) as this is the way a SPA routes with server because Javascript application should know the history of the client request and handle the views downloaded from Server.
For this we used the Kendo UI framework and more specifically the kendo Router which integrates into the browser history using the fragment part of the URL (#page), making the application states book-markable and linkable. It is also used for programmatic navigation to a given state. 

## The whole process
So the whole scenario is the following: 
* A user in order to perform the login request to the server sends a unique identifier named "sessionKey" to the Http request in the Http Request Header. This Identifier is unique per client tab because is instantiated in the login page and is unique per tab.
* When the server gets this request for login from client it creates a ClaimsPrincipal which contains as a Claim the "sessionKey" which has been sent from client via Request Header. 
* Server with the above ClaimsPrincipal performs HttpContext.SignInAsync: 
` await HttpContext.SignInAsync(CookieAuthenticationDefaults.AuthenticationScheme, principal, authenticationProperties);`  
which actually creates Session and the authentication ticket.
* Server responds back to the client as a response this encrypted authentication ticket.
* After that web browsert client has to perform every request to the server by sending in the query string as pararanter the authentication ticket.
* Then server when it receives this ticket, it refreshes it (if needed) and respond back every time this refreshed authentication ticket. Server also uses this authentication ticket to identify the correct session every time and attach this session to the HttpContext.Session parameter of the request,
* Client is responsible to refresh from its side this authentication ticket and request from the server with this new session -authentication ticket.


