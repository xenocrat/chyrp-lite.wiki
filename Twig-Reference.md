Twig is Chyrp Lite's template engine. All blog and administration pages are constructed by processing one or more template files known as __twigs__, each of which provides a piece of the web page that will eventually be displayed to the visitor. Twig files use a ".twig" file extension.

The original Twig template engine was created for Chyrp by [Armin Ronacher](https://github.com/mitsuhiko). Chyrp Lite has since integrated the standalone version maintained by [Fabien Potencier](https://github.com/twigphp) at [SensioLabs](http://twig.sensiolabs.org). Be sure to read the extensive documentation for designers and developers available at the [Twig homepage](http://twig.sensiolabs.org) when creating new templates or updating old ones.

Please read the [Twig Reference (Legacy)](Twig-Reference-(Legacy)) for further information on the version of Twig integrated with Chyrp Lite's "Saxaul" and "Kordofan" releases.

## Syntax

Here’s a an example of the syntax used by Twig for performing various functions:

    <!DOCTYPE HTML>
    {# This is a comment #}
    <title>{% block title %}Page Title Goes Here{% endblock %}</title>
    {% if show_navigation %}
    <nav>
      <ul>
      {% for item in navigation %}
        <li><a href="{{ item.href | fix }}"> {{ item.caption }}</a></li>
      {% endfor %}
      </ul>
    </nav>
    {% endif %}
    <article>
    {% block body %}
    {% for article in articles %}
    {{ article.title }}
    {% else %}
    There aren't any articles!
    {% endfor %}
    {% endblock %}
    </article>

## Leaf

Leaf is Chyrp Lite's Twig extension class. Leaf adds many useful functions and filters to the default set provided by the Twig template engine:

### Functions

Name | Description
-------- | -----------
`url` | Return the fully qualified URL for the supplied action.
`admin_url` | Return the admin URL for the supplied action and/or parameters.
`self_url` | Return the URL of the current page.
`module_enabled` | Return `true` if the supplied module is enabled.
`feather_enabled` | Return `true` if the supplied feather is enabled.
`password_strength` | Returns a numeric score for strength of the supplied password.
`paginate` | Paginate the supplied array.

Modules may also provide Twig functions as callable methods in the form `twig_<<name>>()`.

### Filters

Name | Description
---- | -----------
`camelize` | Convert string to camelcase.
`checked` | Outputs a HTML `checked` attribute if the subject evaluates to `true`.
`contains` | Searches a string, array, or object and returns `true` if it contains the supplied string.
`decamelize` | Remove camelcase from a string.
`depluralize` | Undo pluralization.
`download` | Return a download link for a file in the uploads directory.
`fix` | Escape HTML, and optionally quotes, in the string.
`filesizeformat` | Takes a number of bytes and displays it as "n KB", "n MB", or "n GB".
`gravatar` | Retrieve an avatar image for the user, optionally within an `<img>` tag.
`inspect` | Does `var_export()` on the variable and displays the result for inspection.
`match` | Does a `preg_match()` on the subject with the supplied pattern or array of patterns.
`normalize` | Convert all excessive whitespace (including linebreaks) into a single space.
`oneof` | Returns the first of the supplied values that is not empty.
`pluralize` | Return the pluralization of a string, or if the supplied number is 1, don’t pluralize.
`repeat` | Repeat the string n times.
`sanitize` | Remove special characters from a string.
`sanitize_html` | Disable scripts and obnoxious attributes in HTML.
`selected` | Outputs a HTML `selected` attribute if the subject matches any of the supplied arguments.
`strftimeformat` | Format the timestamp using standard [strftime rules](http://php.net/strftime).
`token` | Return a salted and hashed SHA1 token using the string or array of strings.
`translate` | Translate the string using the default l10n domain, or optionally the supplied domain.
`translate_plural` | Translate the singular or supplied plural string, judged by the supplied number.
`translate_search` | Search registered l10n domains for a translation of the string.
`truncate` | Truncate a string to the supplied maximum length.
`uploaded` | Return a fully qualified URL for a file in the uploads directory.

Modules may also provide Twig filters as callable methods in the form `twig_<<name>>()`.