Chyrp Lite allows you to extend your blog with powerful themes that can radically alter its presentation and behaviour, using the [Twig](Twig-Reference) template engine. Themes are added to Chyrp Lite by copying them into the _themes_ directory in the Chyrp Lite installation, where each theme should be located in its own subdirectory. A fresh install of Chyrp Lite comes with six themes.

## Theme Structure
A Chyrp Lite theme is structured as follows:

* theme
    * _[content](#content)_
        * _post.twig_
        * _preview.twig_
    * _[feathers](#feathers)_
        * _audio.twig_
        * _link.twig_
        * _photo.twig_
        * _quote.twig_
        * _text.twig_
        * _uploader.twig_
        * _video.twig_
        * _missing.twig_
    * _[filters](#filters)_
        * _bazbarfoo.php_
    * _[forms](#forms)_
        * user
            * _register.twig_
            * _login.twig_
            * _controls.twig_
            * _lost\_password.twig_
            * _reset\_password.twig_
    * _[functions](#functions)_
        * _foobarbaz.php_
    * _[info.php](#infophp)_
    * _[javascripts](#javascripts)_
        * JavaScript files.
    * _[layouts](#layouts)_
        * _default.twig_
    * _[pages](#pages)_
        * _403.twig_
        * _404.twig_
        * _archive.twig_
        * _drafts.twig_
        * _index.twig_
        * _page.twig_
        * _search.twig_
        * _updated.twig_
        * _view.twig_
    * _[stylesheets](#stylesheets)_
        * _all.css_
        * _custom.inc.css_

### Metadata

##### info.php
This file contains attribution and version information that Chyrp Lite will display in the administration console.

### Layouts
The _layouts_ directory contains _default.twig_ that provides the container for every blog page rendered by Chyrp Lite.

### Pages
The _pages_ directory contains template twigs that extend _default.twig_ in different contexts. If you add new pages to your blog, they can be given a unique appearance by adding a twig for them in this directory, using the naming convention _page\_&lt;&lt;page URL&gt;&gt;.twig_. You can also add "matter" templates to this directory, using the naming convention _matter\_&lt;&lt;name&gt;&gt;.twig_. Matter is static templated content not backed by the database.

##### 403.twig
extends: _layouts/default.twig_

This twig is the template for a 403 (forbidden) error page.

##### 404.twig
extends: _layouts/default.twig_

This twig is the template for a 404 (resource not found) error page.

##### archive.twig
extends: _layouts/default.twig_

This twig is the template for a page that displays a chronological archive of blog posts.

##### drafts.twig
extends: _layouts/default.twig_

This twig is the template for a page that displays the draft blog posts of a logged-in user.

##### index.twig
extends: _layouts/default.twig_

This twig is the template for a page that displays the blog index.

##### page.twig
extends: _layouts/default.twig_

This twig is the template for displaying [pages](Glossary-of-Terms#page) (articles published separate from your blog content).

##### search.twig
extends: _layouts/default.twig_

This twig is the template for a page that displays the blog posts returned a search.

##### updated.twig
extends: _layouts/default.twig_

This twig is the template for a page that displays updated posts in order of update.

##### view.twig
extends: _layouts/default.twig_

This twig is the template for a page that displays a single blog post in isolation.

### Content

##### post.twig
This twig renders blog posts. It is extended by whichever [feather](Glossary-of-Terms#feather) was used to create the post.

##### preview.twig
This twig renders previews in an iframe on the __Write__ pages. The twig should display an approximation of how the text will appear in a published post or page.

### Feathers
The _feathers_ directory contains twigs dedicated to rendering various [feathers](Glossary-of-Terms#feather).

##### text.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render plain text blog posts handled by the text feather.

##### audio.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render audio posts handled by the audio feather.

##### video.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render video posts handled by the video feather.

##### link.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render link posts handled by the link feather.

##### photo.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render photo posts handled by the photo feather.

##### quote.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render quoted text blog posts handled by the quote feather.

##### uploader.twig
extends: _content/post.twig_

This twig allows Chyrp Lite to render blog posts with attached files handled by the uploader feather.

##### missing.twig
extends: _content/post.twig_

This twig is displayed as a fallback if the theme does not have a template to support a feather type.

### Forms
The _forms_ directory contains twigs that contain HTML forms for various purposes.

##### user/register.twig
extends: _layouts/default.twig_

This twig allows a visitor to your blog to become a registered user.

##### user/login.twig
extends: _layouts/default.twig_

This twig allows a registered user to log in.

##### user/controls.twig
extends: _layouts/default.twig_

This twig allows a registered user to change various details, including their password.

##### user/lost\_password.twig
extends: _layouts/default.twig_

This twig allows a registered user to reset their password.

##### user/reset\_password.twig
extends: _layouts/default.twig_

This twig displays a password reset form that can only be accessed within 1 hour of request.

### Filters
The _filters_ directory can contain custom Twig filters to be used in theme templates. Custom filters must have a filename matching the filter name, with the extension _.php_. The PHP script in the file should return an anonymous function that implements the desired behaviour. An example `bazbarfoo` custom filter, _bazbarfoo.php_, is included with all bundled themes.

### Functions
The _functions_ directory can contain custom Twig functions to be used in theme templates. Custom functions must have a filename matching the function name, with the extension _.php_. The PHP script in the file should return an anonymous function that implements the desired behaviour. An example `foobarbaz` custom function, _foobarbaz.php_, is included with all bundled themes.

### JavaScripts
The _javascripts_ and _js_ directories contain JavaScript files that will be loaded by the theme's pages. Files with names containing _.inc.js_ will not be served to the visitor.

### Stylesheets
The _stylesheets_ and _css_ directories contain CSS files that will be loaded by the theme's pages. Files with names containing _.inc.css_ will not be served to the visitor, allowing you to `@import` them in one of your other stylesheets. For all bundled themes, the sytlesheet _custom.inc.css_ is empty and pre-configured as [CSS cascade layer](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Cascade_layers), providing a simple way to do basic theme customisation.