# Quick start using Neko and HaxeServer

### 1. Install ufront-mvc from haxelib
Start by installing ufront and its dependencies using Haxlib. In the command line, write the following:
`
haxelib install ufront
`
This should download the ufront libraries as well as other libraries needed.

### 2. Create a new Neko project with a Main.hx
Create a new neko project - either manually creating a Main.hx using your favourite codeeditor, or using a IDE like FlashDevelop. The Main.hx should be placed in a **src** folder, and you should also prepare a **bin** folder for your compiled output.

If you are using FlashDevelop, you should add `ufront-mvc` to _Project>Compiler Options>Libraries. 

The **Main.hx** should look like this:
```
// src/Main.hx
package ;

import thx.util.Imports;
import ufront.web.AppConfiguration;
import ufront.web.mvc.MvcApplication;

class Main 
{
	static function main() 
	{
		Imports.pack("controller", false);
		var application = new MvcApplication(new AppConfiguration("controller"));
		application.execute();
	}
}

```
### 3. Creating a Home controller
Add a new **controller** directory to your **src** folder, and create the following **HomeController.hx** in that one:
```
//src/controller.HomeController.hx
package controller;
import ufront.web.mvc.Controller;

class HomeController extends Controller
{
	public function index() 
	{
		trace('Hello console');
		return "Hello world";
	}	
}
```
### 4a. Compile the project using FlashDevelop
If you're using FlashDevelop, you should change the _Project>Output>General>output file_ to **bin\index.n**. You should now be able to build the example using **F8**, and it should produce the file **bin/index.n**.

### 4b. Manual compiling using build.hxml
If you are compiling manually, you should create a **build.hxml** file in your project root (one level above the **src** and **bin** folders. The build.hxml should look like this:
```
-cp src 
-cp F:/HaxeToolkit/haxe/lib/ufront-mvc/1,0,0-alpha,1/src # NOTE: You shouldn't need this line...
-lib ufront-mvc
-neko ../bin/index.n 
-main Main

```
You should then be able to compile the project by using the command line:
```
> haxe build.hxml
```
As a result, the **bin/index.n** should be created.

### 5. Testing the page using HaxeServer
The easiest way to try your solution is to use Haxe's quick and easy webserver, HaxeServer.
Using the command line terminal, navigate to the **bin** directory where the **index.n** is created.
Start HaxeServer in that directory by just writing _haxeserver_ in the terminal. You should see the message "Starting Neko Server on localhost:2000" written out. In the following example we assume that the **bin** folder is located inside **D:\TestUfront\**:
```
D:\testproject\bin > haxeserver
Starting Neko Server on localhost:2000
```
Now you should be able to surf to your newly created web index page using the browser url `http://localhost:2000/index.n`!
You should see the message "Hello world!" written on the browser page, and in the browser console (for example FireBug) you should see the traced message `HomeController.index(8): Hello console`.

### 6. Build and run the testpage from FlashDevelop 
You could configure the FlashDevelop project to automatically run the solution in the browser after compiling.
Edit the settings in Project>Properties>TestProject>Run Custom Command... to `http://localhost:2000/index.n`. After that, pressing **F5** in FlashDevelop should compile the project and open the index page in the browser.
