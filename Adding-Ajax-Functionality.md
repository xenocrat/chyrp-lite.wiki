Module authors wishing to add ajax functionality should target the following URL in their JavaScripts:

    "<?php echo Config::current()->chyrp_url; ?>/includes/ajax.php"

This special [route](Routes-and-Controllers) offers a [trigger](Introduction-to-Triggers)-based framework for responding to ajax requests.

The routing process is as follows:

1. Offer request to core ajax functions for processing.
2. Call `ajax()` trigger functions in enabled modules.
3. Call the `"ajax_".$_POST['action']` [trigger](Introduction-to-Triggers#calls).
4. Serve a 400 error if no responders are found.

## Responding to Ajax Requests

There are two slightly different methods for responding to ajax requests, the second method available only if you set a route action when the ajax request was sent from your JavaScript.

#### Without a Route Action

Adding an `ajax()` trigger function to your module will allow it to intercept all ajax requests. This method should be used with caution; your trigger function may be passed requests intended for other modules.

Throwing errors can impede the functionality of other modules by terminating the routing process, therefore your trigger function should remain silent when encountering an anomalous request. If your module needs to be able to throw errors in response to anomalous requests, you should create a trigger function to respond to your unique route action (see below).

On success your trigger function should return the requested object and then `exit`.

#### With a Route Action

By providing a unique route action in your ajax [POST request](http://en.wikipedia.org/wiki/POST_(HTTP)), you can ensure exclusive access to the request for your module. Adding an `ajax_foobarbaz()` trigger function to your module will enable it to respond to requests sent with `$_POST['action'] == foobarbaz`.

Your trigger function should return an appropriate response object to your JavaScript on either success or failure, and then `exit`.

## JSON responses

Module authors are encouraged to use the [helper function](Introduction-to-Helpers#responding-to-requests) `json_response()` when responding to ajax requests. `json_response()` encodes a response object containing two properties: `text` and `data`. Authors are encouraged to always populate the text property with a human-readable response message. The data property can contain any arbitrary JSON encodable data.