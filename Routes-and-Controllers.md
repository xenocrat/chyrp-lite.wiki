A route is the logic that analyses the URL requested by a visitor, and takes them to the page where it thinks they want to go. Routes are handled by controllers. In a standard Chyrp Lite installation, there are two controllers: __main__ and __admin__. The main controller handles all the actions a visitor to your blog might want to take, such as viewing pages and doing searches, whilst the admin controller handles all the actions a logged-in administrator might want to take. Below is a list of actions handled by the main controller.

Action | Description
--------|--------------
_index_ | The blog index (also default action)
_view_ | Viewing an individual blog post
_login_ | Log-in page for registered users
_register_ | User registration page
_lost_password_ | Password recovery page
_tags_ | Page containing a tag cloud
_tag_ | List of posts tagged with...
_search_ | Results page for searches
_archive_ | The blog archive pages
_feed_ | Redirects to the RSS feed
_category_ | All posts in the category...

## How do routes work?

Routes determine what you want to do or where you want to go by analysing the URL you have requested. Often a URL will be ambiguous, it will not be clear what you want to do or where you want to go. It's the job of the controller to parse the URL and figure out what to do by trying actions that “look like” the URL should go to them. Here is the workflow Chyrp Lite uses when you request a URL:

1. Receive URL request.
* Controller is prepared.
* Route is initiated with the prepared controller.
* Route determines based on the requested URL which actions to attempt.
* Route loops through all possible actions until one returns `true`.

Once a solution returns `true` the route will stop trying alternatives. It is the job of the controller to display the page. If the route tries all the possibilities and all return `false` it will direct the visitor to the 404 (not found) error page as a last resort.

## Custom Routes

Custom routes are just ways of mapping a certain URL (relative to your install) to a particular action, so when visitors view that URL it is interpreted as whatever you set it to. Custom routes are defined in the file `config.yaml.php` which can be found in the "includes" folder of your Chyrp Lite installation. Modules can also define custom routes, in order to add special features and different viewing modes to your blog. To define custom routes, open the file `config.yaml.php` in a text editor and add your routes, one per line, beneath the word "routes:" in the file. For example:

    routes:
      blog: index
      stuff: tag;name=stuff

This would map `http://yourdomain.net/blog` to `http://yourdomain.net/index`. It would also map `http://yourdomain.net/stuff` to the *view tag* page, with “stuff” selected as the tag to be viewed.

## Targeting Actions

When you browse your blog, route actions will appear in your web browser's address bar as part of the URL path. You can target actions in Twig statements. For example, the following statement will evaluate to `true` only if the current page is the blog index:

    {% if route.action == "index" %}

You can also use Twig statements to insert the correct URL for a particular action into your blog pages. For example, the following statement will insert the URL for the blog archive page:

    {% url "archive" %}