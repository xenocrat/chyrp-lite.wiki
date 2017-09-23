Twig is Chyrp Lite's template engine. Each page of a Chyrp Lite website is constructed by processing one or more template files known as __twigs__, each of which provides a piece of the web page that will eventually be displayed to the visitor. Twig files use a ".twig" file extension.

The Twig template engine was originally created for Chyrp by [Armin Ronacher](https://github.com/mitsuhiko). In the years since its creation, Twig has been actively developed as a standalone project so that it has gained in features and performance over the original. Chyrp Lite has adopted this standalone version, maintained by [Fabien Potencier](https://github.com/twigphp) at SensioLabs. Whether creating new templates or updating old ones, be sure to read the extensive documentation for designers and developers available at the [Twig homepage](http://twig.sensiolabs.org).

## Leaf
[Leaf](https://github.com/xenocrat/chyrp-lite/blob/master/includes/lib/Leaf.php) is Chyrp Lite's Twig extension class. Leaf adds many useful functions and filters to the default set provided by the Twig template engine:

### Functions

Name | Description
-------- | -----------
`feather_enabled()` | Return `true` if the supplied feather is enabled.
`is_url()` | Does the string look like a web URL?
`is_email()` | Does the string look like an email address?
`module_enabled()` | Return `true` if the supplied module is enabled.
`password_strength()` | Returns a numeric score for strength of the supplied password.
`paginate()` | Paginate the supplied array.
`self_url()` | Return the URL of the current page.
`url()` | Return the canonical URL for an action, optionally using the named Controller.
`authenticate()` | Generates an authentication token for the visitor.
`generate_captcha()` | Generates a captcha form element.
`mailto()` | Returns the `<a>` attributes for obfuscated mailto.

Modules may provide functions as callable methods in the form `twig_function_<<name>>()`.

### Filters

Name | Description
---- | -----------
`add_scheme` | Prefixes a URL with a scheme if none was detected.
`camelize` | Convert string to camelcase.
`checked` | Outputs a HTML `checked` attribute if the subject evaluates to `true`.
`contains` | Searches a string, array, or object and returns `true` if it contains the supplied string.
`decamelize` | Remove camelcase from a string.
`depluralize` | Undo pluralization.
`download` | Return a download link for a file in the uploads directory.
`fix` | Neutralize HTML, and optionally quotes, in the string.
`filesizeformat` | Takes a number of bytes and displays it as "n KB", "n MB", or "n GB".
`gravatar` | Retrieve an avatar image for the user, optionally within an `<img>` tag.
`inspect` | Does `var_export()` on the variable and displays the result for inspection.
`match` | Does a `preg_match()` on the subject with the supplied pattern or array of patterns.
`normalize` | Convert all excessive whitespace (including linebreaks) into a single space.
`oneof` | Returns the first of the supplied values that has a substantial value.
`pluralize` | Return the pluralization of a string, or if the supplied number is 1, don’t pluralize.
`repeat` | Repeat the string n times.
`sanitize` | Remove troublesome characters from a string, typically for class names.
`sanitize_html` | Disable scripts and obnoxious attributes in HTML.
`selected` | Outputs a HTML `selected` attribute if the subject matches any of the supplied arguments.
`strftimeformat` | Format the timestamp using standard [strftime rules](http://php.net/strftime).
`thumbnail` | Returns a thumbnail `<img>` tag for an uploaded image, optionally with enclosing `<a>` tag.
`token` | Return a salted and hashed SHA1 token using the string or array of strings.
`translate` | Translate the string using the default l10n domain, or optionally the supplied domain.
`translate_plural` | Translate the singular or supplied plural string, judged by the supplied number.
`translate_search` | Search registered l10n domains for a translation of the string.
`truncate` | Truncate a string to the supplied maximum length.
`uploaded` | Return an absolute URL for a file in the uploads directory.

Modules may provide filters as callable methods in the form `twig_filter_<<name>>()`.