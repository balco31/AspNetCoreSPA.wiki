# Authentication
The problem with default Cookies Authentication mechanism is that the cookie (which is the authentication ticket is  is sent from client to server in order client to identify itself)  is stored in client Browser's Cookie section and is unique for a domain for the whole browser. 

An alternative should be to send the cookie via http post or get requests from client side via js code (i.e. js ajax calls). However this solution does not help us in the case user refreshes the page from browser (because this refresh sends only to the server the get request from client's browser url). A second idea was to send the cookie authentication ticket into url as a url parameter. So the server will identify the call from this url parameter.

