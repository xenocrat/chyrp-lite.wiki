Twig is Chyrp Lite's template engine. Each page of a Chyrp Lite website is constructed by processing one or more template files known as __twigs__, each of which provides a piece of the web page that will eventually be displayed to the visitor. Twig template files use a ".twig" file extension.

The Twig template engine was originally created for Chyrp by [Armin Ronacher](https://github.com/mitsuhiko). In the years since its creation, Twig has been actively developed as a standalone project so that it has gained in features and performance over the original. Chyrp Lite has adopted this standalone version, maintained by [Fabien Potencier](https://github.com/twigphp) at SensioLabs. If you want to create or modify a template file, be sure to read the extensive documentation for designers and developers available at the [Twig homepage](http://twig.sensiolabs.org).

## Leaf
[Leaf](https://github.com/xenocrat/chyrp-lite/blob/master/includes/lib/Leaf.php) is Chyrp Lite's Twig extension class. Leaf adds many useful functions and filters to the default set provided by the Twig template engine:

### Functions

Name | Description
-------- | -----------
`url()` | Return the canonical URL<sup>\[[note](About-URLs)\]</sup> for an action, optionally using the named Controller.
`self_url()` | Return the URL<sup>\[[note](About-URLs)\]</sup> of the current page.
`authenticate()` | Generates an authentication token for the visitor.
`module_enabled()` | Return `true` if the supplied module is enabled.
`feather_enabled()` | Return `true` if the supplied feather is enabled.
`password_strength()` | Returns a numeric score for strength of the supplied password.
`is_url()` | Does the string look like a web URL?
`is_email()` | Does the string look like an email address?
`generate_captcha()` | Generates a captcha form element.
`paginate()` | Paginate the supplied array.
`posted()` | Returns a `$_POST` value if set, otherwise returns the supplied fallback value.
`mailto()` | Returns an obfuscated mailto: URL.

Modules may provide functions as callable methods in the form `twig_function_<<name>>()`.

### Filters

Name | Description
---- | -----------
`repeat` | Returns the supplied string, repeated n times.
`camelize` | Converts string to camelcase.
`decamelize` | Removes camelcase from a string.
`normalize` | Converts all excessive whitespace (including linebreaks) into a single space.
`truncate` | Truncates a string to the supplied maximum length.
`pluralize` | Returns the pluralization of a string, or if the supplied number is 1, don't pluralize.
`depluralize` | Undoes pluralization.
`markdown` | Applies Markdown formatting to the supplied text.
`emote` | Converts emoticons in the supplied text to Unicode emoji HTML entities.
`oneof` | Returns the first of the supplied values that has a substantial value.
`fix` | Neutralizes HTML, and optionally quotes, in the string.
`unfix` | Undoes neutralization of HTML and quotes in strings.
`sanitize` | Removes troublesome characters from a string, typically for class names.
`sanitize_html` | Disables scripts and obnoxious attributes in HTML.
`token` | Returns a salted and hashed SHA1 token using the string or array of strings.
`uploaded` | Returns an absolute URL for a file in the uploads directory.
`gravatar` | Retrieves an avatar image for the user, optionally within an `<img>` tag.
`add_scheme` | Prefixes a URL with a scheme if none was detected.
`translate` | Translates the string using the default l10n domain, or optionally the supplied domain.
`translate_plural` | Translates the singular or supplied plural string, judged by the supplied number.
`strftimeformat` | Formats the timestamp using standard [strftime rules](http://php.net/strftime).
`filesizeformat` | Takes a number of bytes and displays it as "n KB", "n MB", or "n GB".
`preg_match` | Does a `preg_match()` on the subject with the supplied pattern or array of patterns.
`preg_replace` | Performs a `preg_replace()` on the supplied string or array.
`contains` | Searches a string, array, or object and returns `true` if it contains the supplied string.
`inspect` | Does `var_export()` on the variable and displays the result for inspection.
`selected` | Outputs a HTML `selected` attribute if the subject matches any of the supplied arguments.
`checked` | Outputs a HTML `checked` attribute if the subject evaluates to `true`.
`download` | Returns a download link<sup>\[[note](About-URLs)\]</sup> for a file in the uploads directory.
`thumbnail` | Returns a thumbnail `<img>` tag for an uploaded image, optionally with enclosing `<a>` tag.

Modules may provide filters as callable methods in the form `twig_filter_<<name>>()`.