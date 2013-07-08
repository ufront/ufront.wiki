**PAGE STATUS**: this page has very basic documentation.  I have tried to include enough technical 
knowledge so that you can get started.  A more user-friendly tutorial will be written at some point.
If there is anything you wish to understand but don't, please get in touch. -jason

## Validation

Every `ufront.db.Object` has: 

* a method `validate():Bool`.  
  It returns true if the object is deemed valid, false otherwise.
* a var `validationErrors:StringMap<String>`
  This will contain a map of any validation errors.  If there are no errors, the map
  is empty.  If you haven't run "validate()" yet, the value is null.  If validation
  returned false, each field which was invalid will have an error message.  The key
  for the map is the name of the field that was invalid. The value is the error message
  given.

The validate() method is filled in by the build macro.  Basically it does this:

* If your class doesn't have validate yet, it creates `override public function validate():Bool`
  with a call to super.validate() (so any validation on super classes also applies), and returns 
  true or false depending on if there were errors.  If you create your own custom validate() function,
  you will need to implement this functionality yourself.
* These fields are ignored for validation: "new", "validate", "id", "created", "modified" (if they are null,
  they will be auto-created)
* Loop through all instance variables (only fields that are saved to DB, "@:skip" fields are ignored):
	* If validate_fieldName exists (eg, `var date:SDate` looks for `function validate_date():Bool`), use that
	* If not, create a blank validation function to use.
	* If there is `@:validate()` metadata, process that (see rules below)
	* If the variable is not Null<SomeType>, it means it can't be null, so put a validation check in.

So there are 3 basic ways to add validation:

1. By default validation will check a variable is not null.  If you want to allow a variable to be null,
   use `:Null<SomeType>` instead of just `:SomeType`
2. Add a `function validate_myVar():Bool` function.  It should take no arguments, and return a Boolean.  You
   can put whatever logic you like in here.  If you find an error, we suggest adding it to the "validationErrors"
   map so an error message is provided.
3. Add @:validate metadata.  You can add as much as you want.  Some examples:

       @:validate(name.length < 25 && name.length > 0)  // check the length
       @:validate(~/[A-Za-z]/.match(name))              // check against a a regular expression
       @:validate(!StringTools.endsWith("bin Laden"))   // use a function to check you're not Bin Laden
       @:validate(_ != "user")                          // "_" is automatically replaced with the variable name.
       @:validate(_.indexOf(".") == -1)                 // Check "name" does not have the character "."
       var name:SString<25>; 

   You can add as many `@:validate` metadata items as you want.

   It would be nice to have a way to define the error message from here also, but this is not yet supported.

If you try to save an object and it is not valid, it will:

* On the server, throw an error.  Use try {} catch {} to work with it, or validate before you call save().
* On the client, it will resolve the promise with a Failure type.  Should this throw instead?  Please discuss :)

## Authorization

There is a method `checkAuthWrite():Bool`, which, if it returns false, will throw an error and prevent an object
from being saved.

An example implementation might be:

```haxe
class BlogPost extends ufront.db.Object
{
	var author:BelongsTo<User>;
	var post:SText;

	override public function checkAuthWrite() {
		if ( author!=getCurrentUser() )
			return false; // You can only edit your own post!
	}
}
```

When calling `save`, `insert` or `update`, an error will be thrown if this returns false.  In these 
methods `validate()` is called first, so you can usually assume a valid object in your `checkAuthWrite()`
method.

There is an equivalent `public function checkAuthRead():Bool` function, but it is not implemented yet.

I also plan to have a `static public function checkAuthSelect():Bool`, a static function which will check
if you are allowed to even search this database.  Currently this is not implemented.

**Security Note:**  These functions are convenience methods, and are called when trying to use "update", "insert"
or "save".  They do not have any effect on the actual database - so if someone writes direct SQL queries etc they
will bypass these authorization checks. 

## Serialization

When using Haxe remoting, or ClientDS, these objects will be serialized on the server, and 
unserialized on the client (or visa versa).  There is a custom serialization and unserialization 
function in use, which takes care to prevent recursive endless loops when using relationship types.

The basic points:

* A macro supplies a list of which fields need to be serialized, and in which order. This minimizes differences between client and server.
* `created` and `modified` will use an Int timestamp, not a Date object.
* ManyToMany relationships will serialize an array of IDs, not the objects themselves
* BelongsTo relationships will serialize just the relationship ID, not the object itself.
* HasOne and HasMany relationships will not be serialized - you must generate a fresh request to find them.
* If you want to use CustomSerialization on top of this, be careful how you implement it.  Don't be afraid to ask for help.
* If your client and server models are out of sync, serialization may well break.  Try to keep them in sync.

## Callbacks

There is a plan to offer a callback system for the following events:

* beforeSave()
* afterSave()
* beforeInsert()
* afterInsert()
* beforeUpdate()
* afterUpdate()
* beforeDelete()
* afterDelete()

I need to decide if these callbacks would affect only a given model, or all objects of a particular model.

If it is for all objects in the model, these could be functions that you override.

If it is for single objects, using an Event Dispatcher would be smarter.

I imagine the callbacks would only be attached for the duration of the request, these would not be callbacks
which are attached, stored in the database, and triggered later.  

Please provide comments.