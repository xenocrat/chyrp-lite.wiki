Twig exposes many variables that can be included in a theme's twig files. Upon rendering, the Twig variable will be replaced with the corresponding value or object. In addition to the variables listed below, [extensions](https://github.com/xenocrat/chyrp-lite/wiki/Extensions) may expose their own variables.

You can use Twig's [filter functions](https://github.com/xenocrat/chyrp-lite/wiki/Twig-Reference#default-filters) to explore, transform, and format these variables.

Variable | Description
-------- | -----------
`$site.url` | Absolute URL to the blog.
`$site.name` | Name of the blog.
`$site.description` | Description of the blog.
`$site.feed_url` | RSS feed URL for the blog.
`$site.email` | Email address associated with the blog.
`$site.timezone` | Local timezone of the site.
`$site.can_register` | `true` if visitors can register as users.
`$site.comments_per_page` | Number of comments per page.
`$theme.url` | Absolute URL to the theme directory.
`$theme.recent_posts` | An array of the 5 most recent blog posts.
`$theme.pages_list` | An array of the site's pages.
`$theme.archives_list` | An array of links to the monthly blog archives.
`$theme.feeds` | Generates a `<link>` for each of your blog's RSS feeds.
`$theme.stylesheets` | Generates a `<link>` for every file in the _stylesheets_ directory.
`$theme.javascripts` | Generates a `<link>` for every file in the _javascripts_ directory.
`$posts.prev_link` | Generates `<a>` tag for earlier posts in the index.
`$posts.next_link` | Generates `<a>` tag for newer posts in the index.
`$posts.paginated` | Object containing the posts for this page of the index.
`$post.feather` | Name of the Feather responsible for rendering a blog post.
`$post.id` | Unique identifier for a blog post.
`$post.created_at` | Timestamp for a blog post.
`$post.url` | Permalink for a blog post.
`$post.title` | Title of a blog post.
`$post.previous.url` | Generates `<a>` tag for the previous post in chronological order.
`$post.next.url` | Generates `<a>` tag for the next post in chronological order.
`$route.action` | The current route action, e.g. "index" or "login".
`$now` | The current time on the web server measured in seconds since the Unix Epoch.
`$GET` | The HTTP GET parameters sent by the browser when the page was requested.
`$POST` | The HTTP POST parameters sent by the browser when the page was requested.
`$sql_queries`| A list of the SQL database queries made by Chyrp during this operation.