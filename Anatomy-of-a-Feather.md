Feathers enable Chyrp Lite to render different types of content in blog posts. Much like [Modules](https://github.com/xenocrat/chyrp-lite/wiki/Anatomy-of-a-Module), Feathers are simply a class that extends the `Feathers` class. Feathers also implement the `Feather` interface, to ensure that all Feathers provide the correct structure.

## Feather Functions
`__init(),` `__install()`, and `__uninstall()` are optional, but the rest are required.

---

##### `__init()`
`__init()` is exactly like the `__construct()` function, but it’s only called after all of the Modules and Feathers are instantiated. It exists because otherwise, calling other Triggers in `__construct()` would be problematic because not every Module/Feather is ready to react.

---

##### `__install()`
`__install()` is called when the Feather is enabled.

---

##### `__uninstall($confirm = false)`
`uninstall()` is called when the Feather is disabled. There is one possible argument, and that’s if your Feather has a _confirm_ [metadata item](https://github.com/xenocrat/chyrp-lite/wiki/Anatomy-of-info.php-Files#feathers); the argument will be a boolean of whether or not the user confirmed the dialogue.

---

##### `submit()`
This is the function called when submitting a post. Note that this controls the entirety of adding posts.

Tasks to be completed here:

1. Create the post.
2. Redirect to either the bookmarklet “Done!” page or to the post’s URL, depending on where they submitted from.

---

##### `update($post)`
This function handles updating the post. That is the only task.

---

##### `title($post)`
This function should return the most logical title for the post. If there is no obvious title field that you can return, use `$post->title_from_excerpt()`.

---

##### `excerpt($post)`
This returns the source for the excerpt. You do not need to do any truncation, it’s handled automatically by wherever it was called from.

---

##### `feed_content($post)`
This returns the content for the feed entry.

---

## Feather Construct Functions
There are a few functions that the `Feather` class provides to Feathers, mainly to be used in the `__construct()` or `__init()` function.

---

##### `$this->setField()`

This sets a field for your Feather, for use on Write/Edit pages.

---

##### `$this->setFilter()`

This function is used for applying a filter to a given attribute:

    function __construct() {
        $this->setFilter(“body”, “markup_post_text”);
    }

---

##### `$this->customFilter()`

Much like like setFilter, but the function passed as the second argument is a function your Feather provides.

---

##### `$this->respondTo()`

Calling this sets your Feather up to respond to a __Trigger__ like a Module would.