# Authentication
The problem with default Cookies Authentication mechanism is that the cookie (which is the authentication ticket is  is sent from client to server in order client to identify itself)  is stored in client Browser's Cookie section and is unique for a domain for the whole browser. 

An alternative should be to send the cookie via http post or get requests from client side via js code (i.e. js ajax calls). However this solution does not help us in the case user refreshes the page from browser (because this refresh sends only to the server the get request from client's browser url). A second idea was to send the cookie authentication ticket into url as a url parameter. So the server will identify the call from this url parameter.

ASP.NETCore Cookies authentication mechanism is really extensible and the extension which will help us is named **CookieManager**. This mechanism is used from Authentication in order to identify from client request the authentication ticket. The default behavior is to identify the authentication ticket from client cookie section request and to respond in that section the authentication ticket. In our case, we just provided a custom implementation where we got the cookie from 
HttpContext.Request.Query: 
`
public string GetRequestCookie(HttpContext context, string key)
{
...
  var cookieFromUrl = context.Request.Query.FirstOrDefault(f => f.Key == "session").Value;
  if (string.IsNullOrEmpty(cookieFromUrl))
  {
      return string.Empty;
  }
  var myTicket = ReadAuthCookie(context, cookieFromUrl);
  if (myTicket != null)
  {
      var claims = myTicket.Principal.Claims;
      // here we can check the values from principals provided from ticket (during login) and the current httpcontext
  }
  return cookieFromUrl;
`