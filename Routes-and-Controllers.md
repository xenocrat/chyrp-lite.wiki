A route is the logic that analyses the URL requested by a visitor, and takes them to the page where it thinks they want to go. Routes are handled by controllers. In a standard Chyrp Lite installation, there are two controllers: __Main__ and __Admin__. The main controller handles all the actions a visitor to your blog might want to take, such as viewing pages and doing searches, whilst the admin controller handles all the actions a logged-in administrator might want to take. Below is a list of actions handled by the Main controller.

Action | Description
--------|--------------
_index_ | The blog index (also default action)
_view_ | Viewing an individual blog post
_login_ | Log-in page for registered users
_logout_ | Log-out the current user
_register_ | User registration page
_lost_password_ | Password recovery page
_search_ | Results page for searches
_archive_ | The blog archive pages
_feed_ | Redirects to the RSS feed

## How do routes work?

Routes determine what you want to do or where you want to go by analysing the URL you have requested. Often a URL will be ambiguous – especially so if you have enabled Chyrp Lite's prettified "clean" URLs – it will not be clear what you want to do or where you want to go. It's the job of the controller to parse the URL and figure out what to do by trying actions that “look like” the URL should go to them. Here is the workflow Chyrp Lite uses when you request a URL:

1. Receive URL request.
* Controller is prepared.
* Route is initiated with the prepared controller.
* Route determines based on the requested URL which actions to attempt.
* Route loops through all possible actions until one returns `true`.

Once a solution returns `true` the route will stop trying alternatives. It is the job of the controller to display the page. If the route tries all the possibilities and all return `false` it will direct the visitor to the 404 (not found) error page as a last resort.

## Custom Routes

Custom routes tell Chyrp Lite to interpret a specific URL (relative to your install) as a particular action. Custom routes are defined in the file `config.json.php` which can be found in the `includes` folder of your Chyrp Lite installation.

#### Adding Custom Routes Manually

To define a custom route manually, open the file `config.json.php` in a text editor and add your routes to the "routes" object in the file. For example, the following would tell Chyrp Lite to interpret  `http://yourdomain.com/blog` as the blog's __index__ action:

    "routes": {
        "blog": "index"
    },

Another example – interpret `http://yourdomain.com/stuff` as the __tag__ action and tell the Tags module to show posts tagged with “foo”:

    "routes": {
        "stuff": "tag;name=foo"
    },

Multiple comma-separated routes can be added to the object:

    "routes": {
        "blog": "index",
        "stuff": "tag;name=foo"
    },


#### Adding Custom Routes Programatically

Modules can add a custom route by calling the `add()` method of the Route class. When a route is added programatically, it will be saved to `config.json.php` therefore routes should be added one time only in your module's [`__install()`](Anatomy-of-a-Module#public-static-function-__install) function and removed in the [`__uninstall()`](Anatomy-of-a-Module#public-static-function-__uninstall) function. See the [Tags](https://github.com/xenocrat/chyrp-lite/blob/master/modules/tags/tags.php#L10) module for an example:

    Route::current()->add("tag/(name)/", "tag");

As part of the routing process, the route will search for [trigger](Introduction-to-Triggers) functions with names that match the current controller and action. The Tags module implements a `main_tag()` trigger function to enable it to respond when the __Main__ controller is initiated with the __tag__ action.

If your module adds custom routes it should also implement the `parse_urls($urls)` function. This function provides the controller with a regular expression it can use to parse your custom route, to determine if the URL is intended for you and also to translate a prettified "clean" URL into a "dirty" argument set. See the [Tags](https://github.com/xenocrat/chyrp-lite/blob/master/modules/tags/tags.php#L120) module for an example:

    public function parse_urls($urls) {
        $urls["|/tag/([^/]+)/|"] = "/?action=tag&name=$1";
        return $urls;
    }

#### Responding to Actions Without a Custom Route

Your module can also respond to an action using a [trigger](Introduction-to-Triggers) function even if it has not added a custom route. As part of the routing process, the route will search for matching trigger functions of the pattern `route_<<action>>()` and your module will be able to respond if it has a function named after the corresponding action. For example, the Likes module uses a `route_like()` trigger function to respond when a visitor clicks on a "Like!" link with the URL `/?action=like`. This method should be used only for actions that do not display content, because it does not allow for clean to dirty URL translation.

## Targeting Actions

When you browse your blog, route actions will appear in your web browser's address bar as part of the URL path. Your blog themes and modules can inspect the action and respond differently to different actions.

#### Actions in Twig

The following statement will evaluate to `true` only if the current page is the blog index:

    {% if route.action == "index" %}

You can also use Twig statements to insert the correct URL for a particular action into your blog pages:

    {{ url('archive') }}

#### Actions in PHP

The following statement will evaluate to `true` only if the current page is the blog index:

    if (Route::current()->action == "index")

You can also request the correct URL for an action by supplying the action to the `url()` helper function:

    url("archive");