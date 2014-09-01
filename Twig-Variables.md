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