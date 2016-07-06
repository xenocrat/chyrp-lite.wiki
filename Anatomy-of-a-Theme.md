Chyrp Lite allows you to extend your blog with powerful themes that can radically alter its presentation and behaviour, using the [Twig](Twig-Reference) template engine. Themes are added to Chyrp Lite by copying them into the _themes_ directory in the Chyrp Lite installation, where each theme should be located in its own subdirectory. A fresh install of Chyrp Lite comes with three themes.

## Theme Structure

These are the minimum required items for a Chyrp Lite theme:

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
    * _[forms](#forms)_
        * user
            * _controls.twig_
            * _login.twig_
            * _lost_password.twig_
            * _register.twig_
    * _[info.php](#infophp)_
    * _[javascripts](#javascripts-or-js)_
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
        * _view.twig_
    * _[screenshot.png](#screenshotpng)_
    * _[stylesheets](#stylesheets-or-css)_
        * CSS files.

## Metadata

##### _info.php_

This file contains attribution and version information that Chyrp Lite will display in the administration console.

##### _screenshot.png_

This image is a preview of the theme. Ideally the dimensions should be 256x192 or multiples thereof.

## _layouts_

The _layouts_ directory contains _default.twig_ that provides the container for every blog page rendered by Chyrp Lite.

## _pages_

The _pages_ directory contains template twigs that extend _default.twig_ in different contexts. If you add new pages to your blog, they can be given a unique appearance by adding a twig for them in this directory, using the naming convention _\<\<page_url\>\>.twig_.

##### _view.twig_
extends: _layouts/default.twig_

This twig is the template for a page that displays a single blog post in isolation.

##### _search.twig_
extends: _layouts/default.twig_

This twig is the template for a page that displays the blog posts returned a search.

##### _page.twig_
extends: _layouts/default.twig_

This twig is the template for a page that displays a paginated blog post, if the pagination module is enabled.

##### _index.twig_
extends: _layouts/default.twig_

This twig is the template for a page that displays the blog index.

##### _drafts.twig_
extends: _layouts/default.twig_

This twig is the template for a page that displays the draft blog posts of a logged-in user.

##### _archive.twig_
extends: _layouts/default.twig_

This twig is the template for a page that displays a chronological archive of blog posts.

##### _403.twig_
extends: _layouts/default.twig_

This twig is the template for a 403 (forbidden) error page.

##### _404.twig_
extends: _layouts/default.twig_

This twig is the template for a 404 (resource not found) error page.

## _content_

##### _post.twig_

This twig renders blog posts. It is extended by whichever [Feather](Glossary-of-Terms#feather) was used to create the post.

##### _preview.twig_

This twig renders previews in an iframe on the __Write__ pages. The twig should display an approximation of how the text will appear in a published post or page.

## _feathers_

The _feathers_ directory contains twigs dedicated to various [Feathers](Glossary-of-Terms#feather).

##### _text.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render plain text blog posts handled by the text Feather.

##### _audio.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render audio posts handled by the audio Feather.

##### _video.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render video posts handled by the video Feather.

##### _link.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render link posts handled by the link Feather.

##### _photo.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render photo posts handled by the photo Feather.

##### _quote.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render quoted text blog posts handled by the quote Feather.

##### _uploader.twig_
extends: _content/post.twig_

This twig allows Chyrp Lite to render blog posts with attached files handled by the uploader Feather.

## _forms_

The _forms_ directory contains twigs that contain HTML forms for various purposes.

##### _user/register.twig_
extends: _layouts/default.twig_

This twig allows a visitor to your blog to become a registered user.

##### _user/login.twig_
extends: _layouts/default.twig_

This twig allows a registered user to log in.

##### _user/lost_password.twig_
extends: _layouts/default.twig_

This twig allows a registered user to reset their password.

##### _user/controls.twig_
extends: _layouts/default.twig_

This twig allows a registered user to change various details, including their password.

## _javascripts_ (or _js_)

The _javascripts_ and _js_ directories contain JavaScript files that will be loaded by the theme's pages.

## _stylesheets_ (or _css_)

The _stylesheets_ and _css_ directories contain CSS files that will be loaded by the theme's pages. Any file named with a _.inc.css_ suffix will not be served to the visitor, allowing you to `@import` the file in one of your other stylesheets.

##### _all.css_

This stylesheet will be used by all devices.

##### _screen.css_

This stylesheet will be used by screen-based devices.

##### _print.css_

This stylesheet will be used by print-based devices.

##### _speech.css_

This stylesheet will be used by speech synthesizers.