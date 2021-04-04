If you want to develop an extension for Chyrp Lite, you should enable debug mode; this is done by creating a file named _DEBUG_ in the _includes_ directory (v2021.03 or greater required) or setting the constant `DEBUG` to `true` at the very top of the file _[common.php](https://github.com/xenocrat/chyrp-lite/blob/master/includes/common.php)_:

    define('DEBUG', true);

### Debug Mode
Debug mode sets PHP [error reporting](http://php.net/manual/en/function.error-reporting.php) to `E_ALL | E_STRICT` and sets the Twig [environment options](http://twig.sensiolabs.org/doc/api.html#environment-options) `debug` and `strict_variables` to `true` to ensure your extension is following best practices for PHP and Twig development. Debug mode also causes Chyrp Lite to be more verbose, reporting backtraces if errors are encountered, and logging a variety of internal operations and failure states to the file _error_log.txt_ in the install directory.

### Tester Mode
In addition to debug mode, Chyrp Lite has a mode suitable for automated testing; this is enabled by supplying the user-agent string "TESTER" when requesting web pages. In tester mode, errors and [Flash](https://github.com/xenocrat/chyrp-lite/wiki/Glossary-of-Terms#flash) notifications will be reported in a simple machine-readable format.