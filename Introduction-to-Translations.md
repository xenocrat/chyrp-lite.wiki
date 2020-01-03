Chyrp Lite uses PHP's [gettext](http://php.net/manual/en/book.gettext.php) extension (where available, or its own gettext shim on Windows servers) to translate all the text it displays to visitors. If you would like to create a translation for Chyrp Lite, you can use the template files provided with each release to do a translation using any [gettext](http://www.gnu.org/software/gettext/manual/gettext.html)-compatible software such as [Poedit](http://poedit.net).

Three things are needed for translations to work:
1. Your server must have installed support for your choice of locale.
2. Your (non-Windows) PHP environment must be built with GNU gettext support.
3. You must create a compiled translation file (ending in .mo extension).

## Translation Domains
Chyrp Lite use multiple translation domains for its core, administration console, feathers and modules; each domain has its own _locale_ folder containing a template file (.pot) that you can use to create a translation file (.mo) for the corresponding component.

## Setting the Locale
Locales will be available for selection on the __Settings > General__ page of the administration console if a valid locale subfolder is present within _includes/locale/_. A subfolder is not required to contain a translation file. This means you will be able to install or test the translation file for an extension even without having a corresponding translation loaded for the core "chyrp" domain – just be sure to create the necessary subfolder within _includes/locale/_ beforehand.

Locale subfolders must match the name of a locale option available on the host system, and be named using a two-letter [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code followed by an underscore ("\_") or a hyphen-minus ("-") and then a two-letter [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code.

## Installation and Testing
There are a number of requirements to successfully install and test a translation file:

1. Create a locale subfolder with a valid name within the component’s _locale_ folder.
2. Within the newly created folder, create another subfolder named _LC\_MESSAGES_.
3. Save your translation in _LC\_MESSAGES_ with the same domain name as the original.
4. Go to __Settings > General__ to switch locale so that your translations will be used.