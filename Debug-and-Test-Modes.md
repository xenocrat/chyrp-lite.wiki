If you want to develop an extension for Chyrp Lite, you should enable debug mode; this is done by setting the constant `DEBUG` to `true` at the very top of the file `common.php`:

    define('DEBUG', true);

Debug mode will set PHP error reporting to `E_ALL | E_STRICT` to ensure your extension is following best practices for PHP development. Debug mode will also cause Chyrp Lite to to be more verbose, reporting a variety of internal operations and failure states using PHP's system logger.

In addition to debug mode, Chyrp Lite has a mode suitable for automated testing; this is enabled by setting the constant `TESTER` to `true` or by supplying the user-agent string "TESTER" when requesting web pages. In test mode, errors and warnings will be reported in a simple machine-readable format.