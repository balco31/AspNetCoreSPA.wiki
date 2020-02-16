# Server Side Views

All the views in our case are rendered in the server as a normal MVC app. We have 2 Layouts: one for the Login and one for the rest of the pages. At the end of these pages we have the start of our JS code needed to be executed in order to start the SPA JS app. As a normal SPA app we need an Entry Point for the Javascript to start its execution. So in our case we have a JS object named "EntryPoint" which is instantiated at the end of out Layouts. In the _LoginLayout :  
`<script>`  
`	var EntryPoint = new ClientScripts.Common.EntryPoint(@modelSerialized);`  
`       EntryPoint.OnInit();`  
`</script>`  
  
And for the normal Layout:  
`<script>`  
`  var EntryPoint = new ClientScripts.Common.EntryPoint(@modelSerialized);`  
`  EntryPoint.OnInit();`  
`</script>`  

As you see in the second case we pass a model in JS object which has some important info about the session which has already been instantiated (this layout is for logged in users). Another difference in these Layouts is that the _layout.cshtml contains the section:  
`<div id="partialViewWrapper">`  
`@{`  
`   IgnoreBody();`  
`}`  
`</div>`  
This is the placeholder where we will put our partials. So this Layout does not render any cshtml body but this is populated from js code with the appropriate partials.

## CustomPartial Views
Every View response from mvc controller is a partial view. This partial view contains also a javascript section:  
`(function () {`  
`         EntryPoint.Router.RegisterView(new ClientScripts.Views.AnotherView(@modelSerialized, '@controllerName', '@Html.Raw(ViewData["Title"])'), @ViewData["IsModal"].ToString().ToLower()).OnInit();`  
`    })();`  
Where in this section we Intantiate the js code for the specific partial and register the instance of this js object into Router instance class of EntryPoint. Therefore EntryPoint knows at a specific point of time which JS code object is every time live for a specific view that is rendered in the page.