Chyrp Lite's __[Model](https://github.com/xenocrat/chyrp-lite/blob/master/includes/class/Model.php)__ class provides a powerful data model for objects that are constructed using SQL data. The core object types of __Post__, __Page__, __User__, and __Group__ all extend the Model class, as do the __Category__, __View__, __Like__, __Pingback__, and __Comment__ objects provided by modules. Extending the Model class means that these object types present a standard interface to their data with transparent caching for improved performance, it allows the objects to easily define how they interrelate, and it allows them to be extended with additional attributes using [trigger](Introduction-to-Triggers) responders.

Let's take a look at what Model can do for our hypothetical __FooBar__ class.

### Constructing an Object

FooBar's `__construct()` method can call `parent::grab($this, $foobar_id)` to have Model handle the SQL query and populate your new object's attributes using the results. Your object will be cached by the `grab()` method so that subsequent requests for the same object will not cause duplicate SQL queries. The query option "read_from" allows an object to be populated from a supplied associative array of values instead of query results.

There are two requirements for `grab()` to work:

1. Your database table name must be the pluralised version of the model name (can be overridden in `$options`).
2. Your database table must have an ID column that uniquely identifies each row.

If the SQL query returns no results, the attribute `$this->no_results` will be set to `true`.

### Searching for Objects

FooBar can provide a `FooBar::find()` method so that callers can request an array of results that match certain criteria without the need for custom SQL queries. All FooBar's `find()` method needs to do is accept an associative array of query options and to call `parent::search(get_class(), $options)`. The query option "placeholders" determines whether the results of the search will be returned as an array of simple arrays, or as an array of objects.

If the search returns no results, an empty array will be returned.

### Editing and Deletion

To do.

### Destroying an Object

To do.

### Discovering Attributes

To do.

### Object Interrelations

To do.