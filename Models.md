**PAGE STATUS**: this page has very basic documentation.  I have tried to include enough technical 
knowledge so that you can get started.  A more user-friendly tutorial will be written at some point.
If there is anything you wish to understand but don't, please get in touch. -jason

* A model can be anything.  This page covers ORM / database mapping.
* Based on Haxe Records <http://haxe.org/manual/spod>
* Uses haxelib-orm library
* Your models extend ufront.db.Object, which is basically:

```haxe
package ufront.db;
class Object extends sys.db.Object
{
	public var id:SUId;
	public var created:SDateTime;
	public var modified:SDateTime;
	
	/* 

	Also, a whole bunch of methods to do:

	data validation
	callbacks / event hooks
	auth methods
	custom haxe serialization
	save() - shortcut for insert/delete

	And some build macros to:

	set up DB relationships
	add static "manager" or "clientDS" fields
	add validation for fields based on metadata
	add some metadata required for DB serialization

	*/
}
```

* You can use UFAdmin to create your tables (it has Nicolas' [DBAdmin](https://github.com/ncannasse/spodadmin) and is quite powerful)
* We should cover general usage here, but for now, see teh SPOD documentation on the Haxe wiki.

## Relationships:

### BelongsTo

For specifying that this object belongs to one, and only one, object from another model.  Examples:

    class Product -> category:BelongsTo<Category>;
    class BlogPost -> author:BelongsTo<User>;
    class Student -> class:BelongsTo<SchoolClass>;
    class Dog -> person:BelongsTo<Person>;

Our build macros make the necessary changes:

```haxe
class BlogPost extends ufront.db.Object
{
	public var author:BelongsTo<User>;
}
```

becomes:

```haxe
class BlogPost extends ufront.db.Object
{
	@:skip public var author(get,set):User;
	public var authorID:SID;

	@:skip var _author:User;
	function get_author() {
		if (_author==null) 
			_author = User.manager.get(authorID);
		return _author;
	}
	function set_author(v:User) {
		if (_author==null) 
			throw "Cannot be null"; // Unless Null<BelongsTo<User>> was specified
		authorID = v.id;
		return _author = v;
	}
}
```

Main points:

* It will create an Int field to store the `authorID` in the database.
* The first time you ask for `author`, it will fetch it based on the ID.  It will keep a copy cached.
* If you set `author`, it will update the ID and the cached object.

Variations: 

    var author:Null<BelongsTo<User>>; // allow value to be null

### HasOne

For specifying that another object belongs to this one.  Examples:

    class Student -> var reportCard:HasOne<ReportCard>;
    class Person -> var dog:HasOne<Dog>;

The main difference from `BelongsTo` is that `BelongsTo` will always store the ID, `hasOne` will
look up the ID on the related table.

The convention with naming IDs is this:

    class Student {
    	var reportCard:HasOne<ReportCard>;
    	// will look for ReportCard.manager.get(studentID)
    }
    class Person {
    	var dog:HasOne<Dog>;
    	// will look for Dog.manager.get(personID)
    }

So: the name of the model, with a lower-case first letter, and with "ID" appended to the end.  If you
wish to specify a different relationKey, you can do so:

    class SchoolClass {
    	// Non standard variable name.  Convention would be "staffMember", but we went for "teacher"
    	public var teacher:BelongsTo<StaffMember>; 
    }
    class StaffMember {
    	// Use @:relationKey metadata to let Ufront know which var name to look for
    	@:relationKey(teacherID) public var schoolClass:HasOne<SchoolClass>
    }


### HasMany

For specifying that a group of other objects belong to this one.  Examples:

    class Author -> var posts:HasMany<Posts>;
    class Person -> var pets:HasMany<Pet>;
    class Teacher -> var classes:HasMany<SchoolClass>;

Similar to HasOne, HasMany will expect a corresponding BelongsTo<T> field on the related class.  It uses convention for guessing the
name of the field storing the related key, and you can use @:relationKey() metadata for specifying a different field name to check
for.  See HasOne<> for details.

### ManyToMany

## See also:

* [[Models (Advanced)]] for info on:
	* Validation
	* Authorization
	* Callbacks
	* Serialization
* [[ClientDS]]
* [[Migrations]]