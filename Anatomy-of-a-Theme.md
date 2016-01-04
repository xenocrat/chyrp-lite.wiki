Chyrp Lite allows you to extend your blog with powerful themes that can radically alter its presentation and behaviour, using a purpose-built template engine named [__Twig__](Twig-Reference). Themes are added to Chyrp Lite by copying them into the `themes` directory in the Chyrp Lite installation, where each theme should be located in its own subdirectory. A fresh install of Chyrp Lite comes with the default theme, Blossom.

## Theme Structure

These are the minimum required items for a Chyrp Lite theme:

* _name of theme_
    * `info.php`
    * `screenshot.png`

    * content
        * `comment.twig`
        * `post.twig`
    * feathers
        * `audio.twig`
        * `link.twig`
        * `photo.twig`
        * `quote.twig`
        * `text.twig`
        * `uploader.twig`
        * `video.twig`
    * forms
        * comment
            * `edit.twig`
            * `new.twig`
        * post
            * `edit.twig`
        * user
            * `controls.twig`
            * `login.twig`
            * `lost_password.twig`
            * `register.twig`
    * images
        * _content not required_
    * javascripts
        * JavaScript files.
    * js
        * JavaScript files.
    * layouts
        * `default.twig`
    * locale
        * _content not required_
    * pages
        * `404.twig`
        * `archive.twig`
        * `drafts.twig`
        * `index.twig`
        * `page.twig`
        * `search.twig`
        * `view.twig`
    * css
        * CSS files.
    * stylesheets
        * CSS files.

## Metadata

##### `info.php`

This file contains attribution and version information that Chyrp Lite will display in the administration console.

---

##### `screenshot.png`

This image is a preview of the theme. Ideally the dimensions should be 256x192 or multiples thereof.

---

## `javaScripts` / `js`

The _javascripts_ and _js_ directories contain JavaScript files that will be loaded by the theme's pages.

## `locale`

The _locale_ directory contains [localized](Extensions#localization) translations of text elements in the theme, providing themes with an easily extensible method to support multiple languages.

## `layouts`

The _layouts_ directory contains _default.twig_ that provides the container for every blog page rendered by Chyrp Lite.

## `stylesheets` / `css`

The _stylesheets_ and _css_ directories contain CSS files that will be loaded by the theme's pages. Any file named with a _.inc.css_ suffix will not be served to the visitor, allowing you to `@import` the file in one of your other stylesheets.

##### `all.css`

This stylesheet will be used by all devices.

##### `print.css`

This stylesheet will be used by print-based devices.

##### `screen.css`

This stylesheet will be used by screen-based devices.

##### `speech.css`

This stylesheet will be used by speech synthesizers.

---

##### `screen.css`

This stylesheet will be used by any web browser that identifies its display medium as "screen".

---

##### `print.css`

This stylesheet will be used by any web browser that identifies its display medium as "print".

---

##### `speech.css`

This stylesheet will be used by any web browser that identifies its display medium as "speech".

---

## `content`

##### `post.twig`

This twig renders blog posts. It is extended by __Feathers__ that enable Chyrp Lite to support different content types.

---

##### `comment.twig`

This twig renders comments for your blog posts, if the comments module is enabled.

---

## `pages`

The _pages_ directory contains template twigs that extend _default.twig_ in different contexts. If you add new pages to your blog, they can be given a unique appearance by adding a twig for them in this directory, using the naming convention _<<page_url>>.twig_.

---

##### `view.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays a single blog post in isolation.

---

##### `search.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays the blog posts returned a search.

---

##### `page.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays a paginated blog post, if the pagination module is enabled.

---

##### `index.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays the blog index.

---

##### `drafts.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays the draft blog posts of a logged-in user.

---

##### `archive.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays a chronological archive of blog posts.

---

##### `404.twig`
_extends: layouts/default.twig_

This twig is the template for a 404 (resource not found) error page.

---

## `feathers`

The _feathers_ directory contains twigs dedicated to various __Feathers__. Feathers are extensions that enable Chyrp Lite to support different content types in blog posts.

---

##### `text.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render plain text blog posts handled by the text Feather.

---

##### `audio.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render audio posts handled by the audio Feather.

---

##### `video.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render video posts handled by the video Feather.

---

##### `link.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render link posts handled by the link Feather.

---

##### `photo.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render photo posts handled by the photo Feather.

---

##### `quote.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render quoted text blog posts handled by the quote Feather.

---

##### `uploader.twig`
_extends: content/post.twig_

This twig allows Chyrp Lite to render blog posts with attached files handled by the uploader Feather.

---

## `forms`

The _forms_ directory contains twigs that contain HTML forms for various purposes.

---

##### `comment/new.twig`

This twig allows visitors to comment on blog posts.

---

##### `comment/edit.twig`

This twig allows visitors and moderators to perform in-place edits on comments.

---

##### `post/edit.twig`

This twig allows a logged-in user to perform in-place edits on their blog posts.

---

##### `user/register.twig`
_extends: layouts/default.twig_

This twig allows a visitor to your blog to become a registered user.

---

##### `user/login.twig`
_extends: layouts/default.twig_

This twig allows a registered user to log in.

---

##### `user/lost_password.twig`
_extends: layouts/default.twig_

This twig allows a registered user to reset their password.

---

##### `user/controls.twig`
_extends: layouts/default.twig_

This twig allows a registered user to change various details, including their password.