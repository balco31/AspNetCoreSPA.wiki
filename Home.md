# AspNet Cookie Authentication without cookie

## The case
There was a need from a customer to create an asp.netcore Application with MVC which will be able to react as a SPA (single page application) but without the usage of an existent SPA JS framework such as Angular. The reason about this was to take the advantages of an MVC application (such as the creation of server side views, the session managemenent etc) but also to have the feeling of a single page application where our web page is downloaded once from the server and the rest of our pages our downloaded async as Partials and be rendered into a specific place holder of base web page.

## Authentication
However Some Issues have been raised during the investigation. One of them was the default Cookies Based authentication mechanism of an asp.netcore MVC app. This authentication is working with a cookie which is stored in the client browser and is unique across all the tabs of the browser, which means that we in all the tabs of the browser we will have the same authenticated user which is beyond of our customer needs. The Actual customer need was the ability to have different client logins per browser tab.

## Session 
Another problem that have been faced was the Session Management. Aspnet core session is strongly coupled with authenticated user identified by the cookie authentication ticket. Session is realy great to have in an application because there you can store important data about the authenticated client and sesson relies in the server for any client request without needing info to be requested again from the backend services.

## Routing 

x in to Because of this need I started working in apsnet-core with the usage of the default Cookie Based authentication Mechanism. This mechanism performs the authentication between web server and http web client (browser) through the usage of the cookie section of an Http request. However in this kind of authentication we can have only one customer -client logged in for each web browser (because of the cookie which can be only one per browser per application domain). But in a SPA environment you may have different client sessions for different client logins through the tabs of a browser.

To solve this puzzle, we can do it by using the url to send and receive the client cookie authentication ticket. So its our client side JS code to perform all the http requests to the server by entering as a url parameter the authentication cookie and of course we need to change the ASP Net Cookie Authentication mechanism to get the cookie from URL and not from cookie section of Http.

In Startup.cs when we are setting up the authentication mechanism in our ASPNet-core app we are using a custom Cookie Manager. services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme) .AddCookie(CookieAuthenticationDefaults.AuthenticationScheme, options => { options.Cookie.Name = "OurApp_Cookie"; options.LoginPath = "/Login/Index"; options.LogoutPath = "/Login/Logout"; options.AccessDeniedPath = "/Login/Index"; options.Cookie.SecurePolicy = CookieSecurePolicy.SameAsRequest; options.CookieManager = new CustomCookieManager(); });

This CustomCookieManager will implement interface ICookieManager and in the method GetRequestCookie we will read the cookie from HttpContext.Request.Query