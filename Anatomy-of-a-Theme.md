Chyrp allows you to extend your blog with powerful themes that can radically alter its presentation and behaviour, using a purpose-built template engine named __Twig__. Themes are added to Chyrp by copying them into the _themes_ directory in the Chyrp installation, where each theme should be located in its own subdirectory. A fresh install of Chyrp Lite comes with the default theme, Blossom.

## Theme Structure

These are the minimum required items for a Chyrp theme:

* _name of theme_
    * `info.yaml`
    * `screenshot.png`

    * content
        * `comment.twig`
        * `post.twig`
    * feathers
        * `text.twig`
    * forms
        * comment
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
        * _content not required_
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
    * stylesheets
        * `print.css`
        * `screen.css`

## Metadata

### `info.yaml`

This file contains attribution and version information that Chyrp will display in the administration console.

### `screenshot.png`

This image is a preview of the theme. Ideally the dimensions should be 256x192 or multiples thereof.

## JavaScripts

The "javascripts" directory contains JavaScript files that will be loaded by the theme's pages.

## Locale

The "locale" directory contains translations of text elements in the theme, providing themes with an easily extensible method to support multiple languages. Translation definition files are named using the [RFC 1766](http://tools.ietf.org/html/rfc1766) naming convention.

## Layouts

The "layouts" directory contains `default.twig` that provides the container for every blog page rendered by Chyrp.

## Stylesheets

### `screen.css`

This stylesheet will be used by any web browser that identifies its display medium as "screen".

### `print.css`

This stylesheet will be used by any web browser that identifies its display medium as "print".

## Content

### `post.twig`

This twig renders blog posts. It is extended by __Feathers__ that enable Chyrp to support different content types.

### `comment.twig`

This twig renders comments for your blog posts, if the comments module is enabled.

## Pages

The "pages" directory contains template twigs that extend `default.twig` in different contexts. If you add new pages to your blog, they can be given a unique appearance by adding a twig for them in this directory, using the naming convention "`page_url`.twig”.

### `view.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays a single blog post in isolation.

### `search.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays the blog posts returned a search.

### `page.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays a paginated blog post, if the pagination module is enabled.

### `index.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays the blog index.

### `drafts.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays the draft blog posts of a logged-in user.

### `archive.twig`
_extends: layouts/default.twig_

This twig is the template for a page that displays a chronological archive of blog posts.

### `404.twig`
_extends: layouts/default.twig_

This twig is the template for a 404 (resource not found) error page.

## Feathers

The "feathers" directory contains twigs dedicated to various __Feathers__. Feathers are extensions that enable Chyrp to support different content types in blog posts.

### `text.twig`
_extends: content/post.twig_

This twig allows Chyrp to render plain text blog posts handled by the text Feather.

## Forms

The "forms" directory contains twigs that contain HTML forms for various purposes.

### `new.twig`

This twig allows visitors to comment on blog posts.

### `edit.twig`

This twig allows a logged-in user to perform in-place edits on their blog posts.

### `register.twig`
_extends: layouts/default.twig_

This twig allows a visitor to your blog to become a registered user.

### `login.twig`
_extends: layouts/default.twig_

This twig allows a registered user to log in.

### `lost_password.twig`
_extends: layouts/default.twig_

This twig allows a registered user to reset their password.

### `controls.twig`
_extends: layouts/default.twig_

This twig allows a registered user to change various details, including their password.

## Twig variables

Twig exposes many variables that can be included in a theme's twig files. Upon rendering, the Twig variable will be replaced with the corresponding value.

Variable | Requires | Description
-------- | -------- | -----------
`$site.url` | | Absolute URL to the blog.
`$site.name` | | Name of the blog.
`$site.description` | | Description of the blog.
`$site.feed_url` | | RSS feed URL for the blog.
`$site.email` | | Email address associated with the blog.
`$site.timezone` | | Local timezone of the site.
`$site.can_register` | | `true` if visitors can register as users.
`$site.comments_per_page` | | Number of comments per page.
`$theme.url` | | Absolute URL to the theme directory.
`$theme.feeds` | | Generates a `<link>` for each of your blog's RSS feeds.
`$theme.stylesheets` | | Generates a `<link>` for every file in the _stylesheets_ directory.
`$theme.javascripts` | | Generates a `<link>` for every file in the _javascripts_ directory.
`$posts.prev_link` | default.twig | Generates `<a>` tag for earlier posts in the index.
`$posts.next_link` | default.twig | Generates `<a>` tag for newer posts in the index.
`$posts.paginated` | default.twig | Object containing the posts for this page of the index.
`$post.feather` | post.twig | Name of the Feather responsible for rendering the post.
`$post.id` | post.twig  | Unique identifier for the post.
`$post.created_at` | post.twig  | Timestamp for the post.
`$post.url` | post.twig  | Permalink for the post.
`$post.previous.url` | post.twig  | Generates `<a>` tag for the previous post in chronological order.
`$post.next.url` | post.twig  | Generates `<a>` tag for the next post in chronological order.
`$post.paginated` | paging.php | `true` if the pagination module is enabled.
`$post.paginated.pages` | paging.php | Number of pages in total for this post.
`$post.paginated.prev_link` | paging.php | Generates `<a>` tag for the previous page of the post.
`$post.paginated.next_link` | paging.php | Generates `<a>` tag for the next page of the post.
`$post.title` | text.twig | Title of the post.
`$post.body` | text.twig | Content of a text post.
`$post.description` | audio.twig | Description of the post.
`$post.audio_player` | audio.twig | Embeds an audio player in the page.
`$post.source` | link.twig | URL to the content.
`$post.name` | link.twig | Name attributed to the link.
`$post.description` | link.twig | Description of the post.
`$post.caption` | photo.twig | Caption for the photo.
`$post.quote` | quote.twig | Content of a quote post.
`$post.source_unfiltered` | quote.twig | Source of the quote - not URL encoded.
`$post.caption` | video.twig | Caption for the video.
`$post.dialogue` | chat.twig | Content of a chat post.