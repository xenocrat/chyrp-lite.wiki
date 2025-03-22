If you want to develop an extension for Chyrp Lite, you should enable debug mode; this is done by creating a file named _DEBUG_ in the _includes_ directory.

## Debug Mode
Debug mode is intended to ease debugging and testing processes. Debug mode has the following effects on Chyrp Lite's behaviour:
1. Sets PHP [error reporting](https://php.net/manual/en/function.error-reporting.php) to `E_ALL | E_STRICT`.
2. Sets the Twig [environment options](https://twig.symfony.com/doc/3.x/api.html#environment-options) `debug` and `strict_variables` to `true`.
3. Logs information and errors to the file _error\_log.txt_ in the install directory.
4. Reports backtraces when errors are encountered.
5. Reports [Flash](https://github.com/xenocrat/chyrp-lite/wiki/Glossary-of-Terms#flash) notification counts using `X-Chyrp-Flash-` response headers.