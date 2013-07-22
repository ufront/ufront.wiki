# App structure

### Model, View, Controller, API, Tasks

- Model

  All your data.  If you're using ufront-orm (or plain Haxe DB records), then each model is a class, and each instance/object of that model represents a row in a database.

  Include in your model:

  - The structure of your data
  - Validation of fields in your model
  - Relationships with other models
  - Permission checks (?)

- View 

  You separate your view (how things look) from your content (usually a model) and your functionality (usually controlled by a controller.)

  Ufront can use different templating engines for views, including haxe.Template, Erazor and Detox.

  Include in your view:

  - The HTML that gets output to the browser
  - Just enough logic to get by (variable here, loop here, etc).  

  Do not include:

  - Complex logic... Someone who only knows HTML should still be able to understand and edit your views.

- Controller
  
  Each controller usually corresponds to a directory in your app, and each action usually corresponds to a route.

  In Ufront, routes are matched to controllers and actions using `haxe.web.Dispatch`

  Your methods look like this:

  	doDefault() return "Homepage";
  	doAboutUs() return "Page for /aboutus/";
  	doContact() return "Page for /contact/";
  	doContact(id:Int) return "Page for /page/$id/";

  See the [Dispatch tutorial](http://haxe.org/manual/dispatch) or my [blog post](http://jasononeil.com.au/2013/05/29/creating-complex-url-routing-schemes-with-haxe-web-dispatch/) for some help creating complex URL routing schemes.
  
  Include in your controllers:

  - receiving input from the HttpContext - POST/GET/Cookies/Sessions etc.  Making sure it's not garbage.
  - Checking somebody is logged in or has permission
  - Calling the appropriate API for the action
  - setting up your views or HttpResponses
  - links to sub-controllers
  - request logic - eg if this request has all the variables, do an API call, otherwise, show a message.
  - soft permission checks - if someone doesn't have permission, let them down gently.  Give them a nice message.
  
  Do not include:

  - Business logic - fetching data, saving data, generating reports, processing instructions etc.  Put this in the API.
  - View: don't generate HTML in the controller, leave it to the view if possible.
  - Data validation: keep it in the model.

- API

  Your API is the business logic of your application.  Not necessarily concerned with who is logged in, whether something is being run from the client, server, command line or other.  The API is available to controllers, and you should keep your business logic in here.

  The idea behind putting your business logic in the API is that you can then re-use it from different controllers (possibly more than one), from both the server and the client (through remoting), as well as from your Task sets, or from the interactive shell.  It gives you options, and separates the business logic from that specific page/controller/action.  It also makes unit-testing your application easier.

  It's best if your API takes sensible, processed data in (eg. if you require an Int, accept an Int, not a String).  And then output the data - a Haxe object, not HTML or a string of some kind.

  Include in your API:

  - Database calls - searching, selecting, inserting, updating, deleting etc
  - Fetching data from remote APIs or web services
  - Gathering information from a file on the server etc
  - Complex processing - if you have complicated business logic, for generating reports etc, it belongs in here
  - Hard permission checks - if someone doesn't have permission, throw an error

  Do not include:

  - Reading data from a HttpRequest.  Leave that to the controller
  - Request logic.  Assume your controller has sorted that for you, and you have sensible data to work with.
  - Validating a model.  Leave that in the model.
  - Generating HTML.  Leave that to the view.

- Tasks

  Tasks are small utilities that can be run by the site administrator, either from the command line, through the admin interface, or in a scheduled job (using CRON or similar).

  Include in your tasks:

  - Validating input data
  - Any logic that only belongs to that task.  If it never needs to be run through a web request or API call, it can stay in a task.

  Don't include:

  - Anything generic enough that it could be used in your API instead.

### Packages and Folder Layout

Proposed structure (feel free to do your own though):
	
	/					# Project root
	/out/				# Output directory (copy this to the server, or run dev server from here)
	/src/				# Haxe source code
	/assets/			# Assets to be included in output (images, fonts, .htaccess, raw HTML, anything)
	/stylesheets/		# Stylesheets.  Could be a Sass/Less/Stylus/HSS project, or just raw CSS.  Output from there...
	/test/				# Unit testing
	/doc/				# Dox generated API documentation
	*.hxml				# Build Files

	# /out/

	index.n 			# or index.php, generated from server.Server
	tasks.n 			# generated from tasks.Tasks
	js/client.js 		# generated from client.Client
	index.html 			# fallback HTML.  Could use for a "Site Maintainance" message etc
	img/				# copied from assets/img
	fonts/				# copied from assets/fonts etc
	css/				# output from "stylesheets" project

	# /src/

	app/				# Package for anything that is generic (ie not client only, not server only)
	app/api/ 				# All API classes go in here
	app/controller/ 		# All Controllers (client or server) go in here
	app/model/ 				# All models go in here
	app/views/ 				# Any compile-time views go in here...
	app/Routes.hx 			# Your default controller.  Will usually sub-dispatch to your other controllers...
	app/Api.hx 				# Your API context - defines which api objects you are exposing to your app.
	app/Assets.hx 			# A compile-time safe way to reference your assets. In future may upload to CDN etc.
	
	client/ 			# Package for any classes that are specific to the client JS app
	client/Client.hx		# Your main client app
	
	server/				# Package for any classes that are specific to the server neko/PHP app
	server/Server.hx    	# Your main server app. Will usually create and execute a UfrontApplication
	server/DB.hx 			# `server.DB.connect()` connects to your default database.

	tasks/				# Package for any classes that are specific to your task sets
	tasks/Tasks.hx			# Command line neko tool to run tasks
	tasks/MyTaskSet.hx		# One of your task sets...

	conf/					# Compile-time JSON configuration files. Loaded and type-checked while compiling.
	conf/app.conf			# Generic app config
	conf/mysql.json.sample	# Database config sample - commit this to your git repo
	conf/mysql.json			# Database config - ".gitignore"

	Config.hx 			# Load the config (either compile time or run time), make it accessible to the app.

	# /assets/

	/js/ 				# 3rd party JS files to include
	/img/				# Images to include
	/fonts/				# Fonts etc
	/.htaccess			# Apache config
	/anythingelse/		# ...

	# /stylesheets/

	Can contain any stylesheet project you like.  The output should be added to "/assets/" so it can be copied.

	# /test/

	/src/				# Source code for unit tests
	/src/app/			# Source code for unit tests in "app" package
	/src/client/		# Source code for unit tests in "client" package etc
	/src/server/		# Source code for unit tests in "server" package etc
	/build/				# The build folder for running unit tests
	/report/			# The report output folder

	# /doc/

	/server.xml 		# Haxe Xml type information for all types used on Server
	/client.xml 		# Haxe Xml type information for all types used on Client
	/tasks.xml 			# Haxe Xml type information for all types used on Tasks
	/out/			 	# The output folder for the HTML documentation
	/out/index.html 	# The output content etc
