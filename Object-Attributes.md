Chyrp Lite's __[Model](https://github.com/xenocrat/chyrp-lite/blob/master/includes/class/Model.php)__ class provides a powerful data model for objects that are constructed using SQL data. Below is a list of attributes for __Post__, __Page__, __User__, __Group__, __Category__, __View__, __Like__, __Pingback__, and __Comment__ objects. These attributes are accessible from PHP using `->` notation and from Twig using `.` notation.

## Post

Attribute| Description
-------- |------------
`feather` | Name of the feather responsible for rendering this blog post.
`id` | Numeric ID for this blog post.
`created_at` | Timestamp for the creation of this blog post.
`updated_at` | Timestamp for the most recent update of this blog post.
`url` | The unique URL (slug) for this blog post.
`slug` | Synonym for `url`.
`post.title` | Title of this blog post.
`previous` | The previous blog post in chronological order.
`next` | The next blog post in chronological order.
`user` | The user who created this post.
`category` | The category this post belongs to.
`views` | The view count for this post.
`likes` | An array of likes added to this post.
`like_count` | A count of the likes added to this post.
`like_link` | HTML fragment for a like/unlike link.
`pingbacks` | An array of pingbacks to this post.
`pingback_count` | A count of the pingbacks for this post.
`comments` | An array of comments on this post.
`comment_count` | A count of the comments for this post.
`latest_comment` | The timestamp of the latest comment.
`commentable` | `true` if the current visitor can comment.

## Page

Attribute| Description
-------- |------------
`id` | Unique identifier for this page.
`created_at` | Timestamp for the creation of this page.
`updated_at` | Timestamp for the most recent update of this page.
`url` | The unique URL (slug) for this page.
`slug` | Synonym for `url`.
`title` | Title of this page.
`public` | Can the page be viewed without permission?
`show_in_list` | Should this page be included in the pages list?
`children` | An array of pages that are children of this page.
`parent` | The parent page of this page.
`user` | The user who created this page.

## User

Attribute| Description
-------- |------------
`group` | The group this user belongs to.
`posts` | An array of posts created by this user.
`pages` | An array of pages created by this user.
`likes` | An array of likes added by this user.
`like_count` | A count of the likes added by this user.
`comments` | An array of comments made by this user.
`comment_count` | A count of the comments made by this user.

## Visitor

Attribute| Description
-------- |------------
`id` | The numeric ID of this user - zero if not logged in.
`logged in` | `true` if the visitor is logged in.

## Group

Attribute| Description
-------- |------------
`users` | An array of users belonging to this group.

## Category

Attribute| Description
-------- |------------
`id` | The numeric ID of this category.
`name` | The category name.
`clean` | The URL-friendly name.
`show_on_home` | `true` if the category can be listed on the homepage.
`url` | The full URL<sup>\[[note](About-URLs)\]</sup> for this category listing.
`post_count` | The number of posts belonging to this category.

## View

Attribute| Description
-------- |------------
`id` | The numeric ID of this view.
`post_id` | The ID of the post that was viewed.
`user_id` | The ID of the user who viewed the post - zero if not logged in.
`created_at` | Timestamp for the viewing.

## Like

Attribute| Description
-------- |------------
`id` | The numeric ID of this like.
`post_id` | The ID of the post that was liked.
`user_id` | The ID of the user who liked the post - zero if not logged in.
`timestamp` | Timestamp for the viewing.
`session_hash` | A hash identifying this user and session combination.

## Pingback

Attribute| Description
-------- |------------
`id` | The numeric ID of this pingback.
`post_id` | The ID of the post that was mentioned.
`source` | The URL of the source that mentioned the post.
`title` | A title identifying the source.
`created_at` | Timestamp for the creation of this pingback.

## Comment

Attribute| Description
-------- |------------
`id` | The numeric ID of this comment.
`body` | The comment text.
`author` | The name of this comment's author.
`author_url` | The URL of this comment's author.
`author_email` | The email address of the author.
`ip` | CRC-24 hash of the commenter's IP address.
`agent` | User agent string from the commenter's browser.
`status` | Status of the comment: approved, denied, spam, or pingback.
`post_id` | The ID of the post that was mentioned.
`user_id` | The ID of the user who commented - zero if not logged in.
`created_at` | Timestamp for the creation of this comment.
`created_at` | Timestamp for the most recent update of this comment.
