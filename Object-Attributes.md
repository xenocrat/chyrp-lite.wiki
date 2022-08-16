Chyrp Lite's __[Model](https://github.com/xenocrat/chyrp-lite/blob/master/includes/class/Model.php)__ class provides a powerful data model for objects that are constructed using SQL data. The core object types of __Post__, __Page__, __User__, and __Group__ all extend the Model class, as do the __Category__, __View__, __Like__, __Pingback__, and __Comment__ objects provided by modules.

Below is a list of attributes for each type of object. These attributes are accessible from PHP using `->` notation and from Twig using `.` notation.

## Post

Attribute| Description
-------- |------------
`feather` | Name of the Feather responsible for rendering a blog post.
`id` | Unique identifier for a blog post.
`created_at` | Timestamp for the creation of a blog post.
`updated_at` | Timestamp for the most recent update of a blog post.
`url` | The unique URL (slug) for a blog post.
`slug` | Synonym for `url`.
`post.title` | Title of a blog post.
`previous` | The previous blog post in chronological order.
`next` | The next blog post in chronological order.
`user` | The user who created this post.

## Page

Attribute| Description
-------- |------------
`id` | Unique identifier for a page.
`created_at` | Timestamp for the creation of a page.
`updated_at` | Timestamp for the most recent update of a page.
`url` | The unique URL (slug) for a page.
`slug` | Synonym for `url`.
`title` | Title of a page.
`public` | Can the page be viewed without permission?
`show_in_list` | Should the page be included in the pages list?
`children` | An array of pages that are children of this page.
`parent` | The parent page of this page.
`user` | The user who created this page.

## User

Attribute| Description
-------- |------------
`group` | The group this user belongs to.
`posts` | An array of posts created by this user.
`pages` | An array of pages created by this user.

## Visitor

Attribute| Description
-------- |------------
`id` | The numeric ID of this user - zero if not logged in.
`logged in` | `true` if the visitor is logged in, `false` if not.

## Group

Attribute| Description
-------- |------------
`users` | An array of users belonging to this group.
