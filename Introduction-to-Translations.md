Chyrp Lite uses PHP's [gettext](http://php.net/manual/en/book.gettext.php) extension (where available, and its own gettext shim on Windows servers) to translate all the text it displays to visitors. If you would like to create a translation for Chyrp Lite, you can use the template files provided with each release to do a translation using any gettext-compatible software such as [Poedit](http://poedit.net).

Two things are needed for translations to work:
1. Your server must have support files installed for your choice of locale.
2. You must create a compiled translation file (ending in .mo extension).

## Translation Domains
Chyrp Lite is split into multiple translation domains for the text strings in its core, administration console, feathers and modules; each domain has its own _locale_ folder containing a template file (.pot) that you can use to create a translation file (.mo) for the corresponding component.

## Setting the Locale
The language used by Chyrp Lite is determined by your choice of locale. The locale also affects other things, such as how dates and numbers are displayed on your blog.

Locales can be selected on the __Settings > General__ page of the administration console if a valid locale subfolder is present within _includes/locale/_. In order to install or test the translation file for an extension, be sure the corresponding locale subfolder exists within _includes/locale/_ beforehand so that you can enable the locale you want to test. A locale subfolder is not required to contain a translation file.

Locale subfolders must match the name of a locale option available on the host system, and be named using a two-letter [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code or a three-letter [ISO 639-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes) language code, optionally followed by an underscore ("\_") or a hyphen-minus ("-") and then a two-letter [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code.

### Platform-specific quirks
Chyrp Lite will try a few tricks to set the locale successfully despite platform-specific quirks on a variety of host systems. For example, if you select "English (United States)" as your locale, Chyrp Lite will attempt to set the following locales until one succeeds:

1. en_US.UTF-8
2. en_US.utf-8
3. en_US.UTF8
4. en_US.utf8
5. English_United States.utf8

## Installation and Testing
There are a number of requirements to successfully install and test a translation file:

1. Create a locale subfolder with a valid name within the component’s _locale_ folder.
2. Within the newly created folder, create another subfolder named _LC\_MESSAGES_.
3. Save your translation in _LC\_MESSAGES_ with the same domain name as the original.
4. Go to __Settings > General__ to switch locale so that your translations will be used.