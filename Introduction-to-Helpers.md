The file _[helpers.php](https://github.com/xenocrat/chyrp-lite/blob/master/includes/helpers.php)_ contains a cornucopia of useful helper functions to assist feather and module development. Each function is fully documented in the source file.

### Sessions

Name | Description
-------- | -----------
`logged_in()` | Returns whether or not the visitor is logged in.
`same_origin()` | Returns whether or not the request was referred from another resource on this site.

### Routing

Name | Description
-------- | -----------
`redirect()` | Redirects to the supplied URL and exits immediately.
`show_403()` | Shows an error message with a 403 HTTP header.
`show_404()` | Shows an error message with a 404 HTTP header.
`url()` | Generate the URL for a supplied action e.g. `url('controls')`.
`self_url()` | Returns the current URL.
`admin_url()` | Generates an admin URL from the supplied components.

### Localization

Name | Description
-------- | -----------
[`__()`](Localizing-Extensions#__text-domain) | Translates a string using PHP-gettext (see [Localizing Extensions](Localizing-Extensions) for more information)
[`_p()`](Localizing-Extensions#_psingle-plural-number-domain) | Translates a plural (or not) form of a string.
[`_f()`](Localizing-Extensions#_fstring-args-domain) | Translates a string with `sprintf()` formatting.

### Time/Date

Name | Description
-------- | -----------
`when()` | Formats a string that isn't a regular `time()` value.
`datetime()` | Formats datetime for MySQL queries.
`now()` | Alias to `strtotime`, for prettiness like `now("+1 day")`.

### Variable Manipulation

Name | Description
-------- | -----------
`fallback()` | Sets the supplied variable if it is not already set, using the supplied arguments as candidates.
`oneof()` | Crawls the supplied set of arguments in search of a candidate that has a substantial value.
`token()` | Salt and hash a unique token using the supplied data.
`random()` | Generates a string of alphanumeric random characters.
`shorthand_bytes()` | Decode shorthand bytes notation from php.ini.
`match()` | Try to match a string against an array of regular expressions.
`xml2arr()` | Recursively converts a SimpleXML object to an array.
`arr2xml()` | Recursively adds an array to a SimpleXML object.
`list_notate()` | Notates an array as a list of things.
`comma_sep()` | Converts a comma-seperated string into an array of the listed values.
`keywords()` | Parse keyword searches for values in specific database columns.

### String Manipulation

Name | Description
-------- | -----------
`pluralize()` | Pluralizes a word.
`depluralize()` | Singularizes a word.
`normalize()` | Attempts to normalize all newlines and whitespace into single spaces.
`camelize()` | Converts a string to camel-case.
`decamelize()` | Undoes camel-case conversion.
`truncate()` | Truncates a string to ensure it is no longer than the requested length.
`fix()` | Neutralizes HTML and quotes in strings for display.
`unfix()` | Undoes neutralization of HTML and quotes in strings.
`sanitize()` | Sanitizes a string of troublesome characters, typically for use in URLs.
`sanitize_html()` | Sanitize HTML to disable scripts and obnoxious attributes.

### Remote Fetches

Name | Description
-------- | -----------
`get_remote()` | Retrieve the contents of a URL, using whatever method is available in the current environment.
`grab_urls()` | Crawls a string and grabs hyperlinks from it.

### Modules and Feathers

Name | Description
-------- | -----------
`module_enabled()` | Determines if a module is currently enabled.
`feather_enabled()` | Determines if a feather is currently enabled.
`cancel_module()` | Temporarily declares a module cancelled (disabled).
`cancel_feather()` | Temporarily declares a feather cancelled (disabled).

### Upload Management

Name | Description
-------- | -----------
`upload()` | Validates and moves an uploaded file to the uploads directory.
`upload_from_url()` | Copy a file from a remote URL to the uploads directory.
`uploaded()` | Generates an absolute URL or filesystem path to an uploaded file.
`upload_tester()` | Tests uploaded file information to determine if the upload was successful.
`unique_filename()` | Generates a unique name for the supplied file in the uploads directory.

### Input Validation and Processing

Name | Description
-------- | -----------
`password_strength()` | Award a numeric score for the strength of a password.
`is_url()` | Does the string look like a web URL?
`add_scheme()` | Prefixes a URL with a scheme if none was detected.
`is_email()` | Does the string look like an email address?
`get_gravatar()` | Get either a Gravatar URL or complete image tag for a specified email address.

### Responding to Requests

Name | Description
-------- | -----------
`json_set()` | JSON encodes a value and checks for errors.
`json_get()` | JSON decodes a value and checks for errors.
`json_response()` | Sends a structured JSON response and exits immediately.
`file_attachment()` | Send a file attachment to the visitor.
`correspond()` | Send an email correspondence to a user about an action we took.