Chyrp Lite's __[Config](https://github.com/xenocrat/chyrp-lite/blob/master/includes/class/Config.php)__ class provides an interface to get and set persistent configuration variables for the site. Extension authors are strongly encouraged to use the __Config__ class to store all settings required by an extension. The optimal place to add settings is in the [`__install()`](Anatomy-of-a-Module#public-static-function-__install) method of a module or feather. Settings should be removed in the [`__uninstall()`](Anatomy-of-a-Module#public-static-function-__uninstall) method when the extension is disabled.

### Access
You can access a singleton reference to the __Config__ class using `Config::current()`.

### Get
Upon instantiation, the class will read the site configuration from the file _includes/config.json.php_ and create a public attribute for each configuration item discovered in the file. This means that getting the value of a configuration variable is as simple as accessing the desired attribute of the __Config__ class, e.g. `Config::current()->name`. Note that modifying an attribute directly will not result in the modified value being written to file; use the `set()` method instead.

### Set
Use the `set()` method to set the value of a configuration variable. The name can be any non-numeric string, and the value can be any JSON-encodable data, e.g. `Config::current()->set("name", "My Awesome Site")`. The method will return `true` for success and `false` for failure.

### Remove
Use the `remove()` method to remove a variable from the site configuration, e.g. `Config::current()->remove("name")`. The method will return `true` for success and `false` for failure.
