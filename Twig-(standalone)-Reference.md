Twig is Chyrp Lite's template engine. The original version of Twig was created for Chyrp by [Armin Ronacher](https://github.com/mitsuhiko). Chyrp Lite has since integrated the standalone version of Twig maintained by [Fabien Potencier](https://github.com/twigphp) with modified syntax.

## Nomenclature

Files written for the Twig template engine are known as __twigs__ and use a ".twig" file extension.

## Syntax

Here’s a an example of the syntax used by Twig for performing various functions:

    <!DOCTYPE HTML>
    {# This is a comment #}
    <title>{% block title %}Page Title Goes Here{% endblock %}</title>
    {% if show_navigation %}
    <nav>
      <ul>
      {% for item in navigation %}
        <li><a href="{{ item.href | fix }}"> {{item.caption }}</a></li>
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

Extensive documentation for designers and developers is available at the [Twig homepage](http://twig.sensiolabs.org).

## Leaf

Leaf is Chyrp Lite's Twig extension class. Leaf adds many useful functions and filters to Twig's default set:

### Functions

Name | Description
-------- | -----------
`url` | Return the fully qualified URL for the given action.
`admin_url` | Return the properly formatted admin URL for the given action and/or parameters.
`self_url` | Return the URL of the current page.
`module_enabled` | Return `true` if the given module name is enabled.
`feather_enabled` | Return `true` if the given feather name is enabled.
`password_strength` | Calculate the strength of the given string if used as a password.
`paginate` | Paginate the given array.

Modules may also provide callable methods that can be used as Twig functions, in the form `twig_myfunction`.

### Filters

Name | Description
---- | -----------
`camelize` | Convert string to camelcase.
`checked` | Outputs a HTML `checked` attribute if the subject evaluates to `true`.
`contains` | Searches a string, array, or object and returns `true` if it contains the supplied string.
`decamelize` | Remove camelcase from a string.
`depluralize` | Undo pluralization.
`fix` | Escape HTML in the string.
`oneof` | Returns the first of the supplied values that is not empty.
`filesizeformat` | Takes a number of bytes and displays it as KB/MB/GB.
`gravatar` | Retrieve an avatar image for the user, optionally within an `<img>` tag.
`inspect` | Dumps the variable for inspection.
`match` | Does a `preg_match` on the subject with the given pattern.
`normalize` | Convert all excessive whitespace (including linebreaks) into a single space.
`pluralize` | Return the pluralization of a string, or if a number is passed and it is 1, don’t pluralize.
`repeat` | Repeat the string n times.
`sanitize` | Remove special characters from a string.
`sanitize_html` | Disable scripts and obnoxious attributes in HTML strings.
`selected` | Outputs a HTML `selected` attribute if the subject matches any of the passed arguments.
`strftimeformat` | Format the timestamp using standard [strftime rules](http://php.net/strftime).
`translate` | Translate the string using either the “theme” domain or the “admin” domain if in Admin.
`translate_plural` | Translate the (singular) string, or the plural string if the number passed is not 1.
`translate_search` | Search registered l10n domains for a translation the string.
`truncate` | Truncate a string to the given maximum length.

Modules may also provide callable methods that can be used as Twig filters, in the form `twig_myfilter`.
