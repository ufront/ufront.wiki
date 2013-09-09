## Setting up ErazorViewEngine

Using Erazor views in Ufront requires setting up the ErazorViewEngine, by adding an instance of it to the ViewEngines.engines list. Here's a simple Main class where this is done, together with some preparation of routes that will take care of any home/index request:

```
// src/Main.hx

import neko.Lib;
import thx.util.Imports;
import ufront.web.AppConfiguration;
import ufront.web.mvc.MvcApplication;
import ufront.web.routing.RouteCollection;
import ufront.web.mvc.ViewEngines;
import ufront.web.mvc.view.ErazorViewEngine;

class Main 
{
    static function main() 
    {
	ViewEngines.engines.add(new ErazorViewEngine()); // <-- Adding Erazor view engine
		
        Imports.pack("controller", false);
        var config = new AppConfiguration("controller");
        
        var routes = new RouteCollection();
        routes.addRoute("/", { controller : "home", action : "index" } );
        routes.addRoute("/home", { controller : "home", action : "index" } );
        routes.addRoute("/home/index", { controller : "home", action : "index" } );
        
        var application = new MvcApplication(config, routes);
        application.execute();
    }
}
```
## Returning a ViewResult from the controller
In the HomeController, we can now return a ViewResult in our action methods. In the example below, we also pass a simple data object to the view:
```
// src/controller/HomeController.hx
package controller;
import ufront.web.mvc.Controller;
import ufront.web.mvc.ViewResult;

class HomeController extends Controller
{
    public function index() 
    {
	return new ViewResult( { name: "Bob", age: 21 } );
    }
}
```
## Erazor template naming conventions
The ViewResult is intelligent enough to search for a view template corresponding to our current controller and action method combination. By default it will look for it in a folder called **view** located in the application root directory (probably **/bin**). 

In the example above, the controller name is **Home**Controller and the action method is **index**(). This means that the view engine will search for a template called **/bin/view/home/index.html**, so let's go ahead and create that file. Here's a simplistic version:
```
<!-- /bin/view/home/index.html -->
<h1>Name: @name</h1>
<p>Age: @age</p>
```
After compiling, for example to a **/bin/index.n** neko file, you can run the neko web server to try it out. Open a command terminal in the /bin directory, write the following ``` \bin> nekotools server -rewrite ``` and browse to **http://localhost:2000**. Now you should see the index.html above written out in your browser, but with the variable fiedls **@name** and **@age** replaced from the data submitted in the HomeController index() method.

If we were to create a view template file for an action method called **bar()** in a controller named **Foo**Controller, this would cause the view engine to look for a template file called **/bin/view/foo/bar.html**.

## Layout templates
We can also use a layout template for the overall design of the site, with the controller methods rendered as included parts. This is done by adding something like **@{wrap("/layout");}** to the controller method template, like this:
```
<!-- /bin/view/home/index.html -->
@{wrap("/layout");}
<h1>Name: @name</h1>
<p>Age: @age</p>
```
This will cause the erazor view engine to look for a layout file called **/bin/view/layout.html**, so let's create that one:
```
<!-- /bin/view/layout.html -->
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title></title>
</head>
<body>
	<p>Before content</p>
	@layoutContent
	<p>After content</p>
</body>
</html>
``` 
Here, the content page (our **/bin/view/home/index.html** file populated with dynamic data) will be rendered in place of the **@layoutContent** variable in the layout file. As a result, the complete written out browser page source code will look like this:
``` 
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="utf-8">
	<title></title>
</head>
<body>
	<p>Before</p>
		<h1>Name: Bob</h1>
		<p>Age: 21</p>
	<p>After</p>
</body>
</html>
``` 