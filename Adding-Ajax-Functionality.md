Chyrp Lite modules that opt to use Ajax should target the URL `/includes/ajax.php` in their JavaScripts. This Ajax [route](Routes-and-Controllers) offers a standardised [trigger](Introduction-to-Triggers)-based framework for responding to Ajax requests.

The routing process for Ajax requests is as follows:
1. Offer request to core functions for processing.
2. Call `ajax()` trigger functions in enabled modules.
3. Call `ajax_action()` trigger functions in enabled modules.

## Responding to Ajax requests

There are two slightly different methods for responding to Ajax requests, depending on whether or not you set a route action when the Ajax request was sent from your JavaScript.

#### Without a Route Action

Adding an `ajax()` trigger function to your Module will enable it to intercept all Ajax requests. This method should be used with caution; your trigger function may be passed Ajax requests intended for other modules. Throwing errors can impede the functionality of other modules by killing the routing process, therefore your trigger function should not send a `return` value or otherwise break the program flow when encountering an anomalous request.

If your module needs to be able to throw errors in response to anomalous requests, you should create a trigger function to respond to your unique route action (see below).

On success your trigger function should return the requested object and then call a `break` statement.

#### With a Route Action

