**PAGE STATUS**: this page has not been documented yet.  Please get in touch if you wish to know more about this topic.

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
### HasOne
### HasMany
### ManyToMany

## See also:

* [[Models (Advanced)]] for info on:
	* Validation
	* Authorization
	* Callbacks
	* Serialization
* [[ClientDS]]
* [[Migrations]]