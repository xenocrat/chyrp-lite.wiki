A route is the logic that matches the URL requested by a visitor with the web page they want to visit. The [__Route__](https://github.com/xenocrat/chyrp-lite/blob/master/includes/class/Route.php) class handles the routing process, delegating authority to a designated controller. In a standard Chyrp Lite installation, there are three controllers: [__Main__](https://github.com/xenocrat/chyrp-lite/blob/master/includes/controller/Main.php), [__Admin__](https://github.com/xenocrat/chyrp-lite/blob/master/includes/controller/Admin.php), and [__Ajax__](https://github.com/xenocrat/chyrp-lite/blob/master/includes/controller/Ajax.php). MainController determines the actions a visitor to your blog might want to take, such as viewing pages and doing searches, whilst the AdminController determines the actions a logged-in administrator might want to take.

## How Do Routes Work?
The ultimate aim of routing is to determine an action. The route action corresponds to a PHP function that will be called and expected to serve a page to the visitor; that function might reside in the controller (a "native" responder) or it might be a [trigger](Introduction-to-Triggers) function existing in an extension, matching the pattern `route_<<action>>()` or `<<controller>>_<<action>>()`. Firstly the Route class will decompose the requested URL and make an initial attempt to determine the action. Next the Route class will hand over to the controller. It's the job of the controller to parse the URL and build a list of actions that "look like" the URL should go to them. If the controller is unable to determine the action, it can delegate to modules using a trigger function. The controller then hands back to the Route class to try each action in turn. Here is the workflow Chyrp Lite uses when you request a URL:

1. Receive URL request.
2. Controller is prepared.
3. Route is initiated with the prepared controller.
4. Route makes an initial attempt at determining the action.
5. Route gives the controller the opportunity to determine the action.
6. If the controller is unable to determine the action, it may delegate to modules.
7. Route loops through all potential actions until one returns `!== false`.

Once a potential action responds with a return value that is `!== false` the Route class will stop trying alternatives. The responding function can use the controller's `display()` method to render the page for the visitor. If Route tries all the possibilities and all return `false` without displaying anything, it will direct the visitor to the 404 (not found) error page as a last resort.

## Custom Routes
A custom route tells the controller to interpret a URL as a particular combination of action and parameters. Custom routes are defined by modules that respond to the [trigger call](Introduction-to-Triggers#calls) `parse_route_main` for MainController, and `parse_route_admin` for AdminController.

### When is a custom route necessary?
Custom routes are necessary only for actions that accept arguments via clean URLs, or actions that do not map directly to a responder function.

### Adding Custom Routes Programatically
Modules can add a custom route by responding to the trigger calls `parse_route_main` and `parse_route_admin`. These triggers fire during the routing process if the controller is not able to determine the action itself. The calls provide the current __Route__ object as a parameter, allowing trigger responders to inspect the route's arguments, modifying the route action and populating `$_GET` parameters as appropriate. See the [Tags](https://github.com/xenocrat/chyrp-lite/blob/master/modules/tags/tags.php) module for an example of a responder that adds a custom route to MainController:

    public function parse_route_main(
        $route
    ): void {
        if ($route->arg[0] == "tag") {
            if (isset($route->arg[1]))
                $_GET['name'] = $route->arg[1];

            $route->action = "tag";
        }
    }

If your module adds custom routes it should also implement a responder for the `parse_urls` [trigger filter](Introduction-to-Triggers#filters). This responder provides the controller with a regular expression it can use to translate a prettified "clean" URL into a "dirty" argument set when the [`url()`](Introduction-to-Helpers#routing) helper is called. See the [Tags](https://github.com/xenocrat/chyrp-lite/blob/master/modules/tags/tags.php) module for an example:

    public function parse_urls(
        $urls,
        $controller
    ) {
        if ($controller instanceof MainController)
            $urls['|/tag/([^/]+)/|'] = '/?action=tag&amp;name=$1';

        return $urls;
    }

### Responding to Actions Without a Custom Route
Your module can also respond to an action using a [trigger](Introduction-to-Triggers) function even if it has not added a custom route, but it will be restricted to using a dirty URL. For example, the Likes module uses a `main_like()` trigger function to respond when a visitor clicks on a "Like!" link with the URL _/?action=like_. This method should be used only for actions that do not display content to avoid exposing dirty URLs to visitors.

## Targeting Actions
When you browse your blog, route actions will appear in your web browser's address bar as part of the URL path. Your blog themes and modules can inspect the action and respond differently to different actions.

### Actions in Twig
The following statement will evaluate to `true` only if the current page is the blog index:

    {% if route.action == "index" %}

You can use Twig's [`url()`](Twig-Reference#functions) function to insert the correct URL for a particular action into your blog pages:

    {{ url('archive') }}

### Actions in PHP
The following statement will evaluate to `true` only if the current page is the blog index:

    if (Route::current()->action == "index")

You can also request the correct URL for an action by supplying the action to the [`url()`](Introduction-to-Helpers#routing) helper function:

    url("archive");

## Overloading Native Responders

You can overload a native responder by creating a module that defines a correctly named trigger function. For example, you can overload MainController's native `main_login()` responder by adding a function named `main_login()` to your module. Your module's responder will be called before the one in MainController and you can decide whether or not to respond to the request. If your function returns `false` the routing process will continue and the native responder will handle the response.