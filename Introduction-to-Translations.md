Where available, Chyrp Lite uses PHP's [gettext](http://php.net/manual/en/book.gettext.php) extension to translate all the text it displays to visitors. If you would like to create a translation for Chyrp Lite, you can use the template files provided with each release to do a translation using any [`gettext`](http://www.gnu.org/software/gettext/manual/gettext.html)-compatible software such as [Poedit](http://poedit.net).

## Translation Domains

Chyrp Lite use multiple translation domains for its core, administration console, feathers and modules; each domain has its own _locale_ folder containing a template file you can use to create a translation file for the corresponding component.

## Setting the Locale

Locales are available for selection on the administration console's __Settings > General__ page if a valid locale subfolder is present within _includes/locale/_.

Locale subfolders must match the name of a locale option available on the host system, and be named using a two-letter [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code followed by an underscore ("\_") or a hyphen-minus ("-") and then a two-letter [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code.

## Installation and Testing

There are a number of requirements to successfully install and test a translation file:

1. Create an appropriately named locale subfolder within _locale_.
2. Within the newly created folder, create another subfolder named _LC\_MESSAGES_.
3. Save your translation in _LC\_MESSAGES_ with the same domain name as the original.
4. Go to __Settings > General__ to switch locale so that your translations will be used.