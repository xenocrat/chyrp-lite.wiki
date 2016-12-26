Feathers enable Chyrp Lite to render different types of content in blog posts. Feathers are simply a class that extends the `Feathers` class and implements the `Feather` interface, to ensure that all feathers provide the correct structure.

## Feather Functions
`__init(),` `__install()`, and `__uninstall()` are optional, but the rest are required.

##### __init()
This function is called after all of the modules and feathers are instantiated. It exists because calling other triggers in your feather's `__construct()` function would be problematic because not every extension is ready to react.

##### __install()
This function is called when the Feather is enabled.

##### __uninstall($confirm)
This function is called when the feather is disabled. There is one possible argument, and that's if your feather has a `confirm` [metadata item](Anatomy-of-info.php-Files#feathers); the argument will be a boolean of whether or not the user confirmed the dialogue.

##### submit()
This is the function called when submitting a post.

##### update($post)
This is the function called when updating a post.

##### title($post)
This function should return the most logical title for the post. If there is no obvious title field that you can return, use `$post->title_from_excerpt()`.

##### excerpt($post)
This returns the source for the excerpt. You do not need to do any truncation, it's handled automatically by wherever it was called from.

##### feed_content($post)
This returns the content for a feed entry.

## Feather Construct Functions
There are a few functions that the `Feathers` class provides to feathers, mainly to be used in the `__construct()` or `__init()` function.

##### $this->setField()

This sets a field for your feather, for use on Write/Edit pages.

##### $this->setFilter()

This function is used for applying a filter to a given attribute.

##### $this->customFilter()

Much like `setFilter`, but the second argument is a function your feather provides.

##### $this->respondTo()

Calling this sets your feather up to respond to a [Trigger](Introduction-to-Triggers) like a Module would.