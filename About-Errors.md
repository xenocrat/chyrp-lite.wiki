Chyrp Lite offers developers a few ways to handle and report errors. The level of error reporting and the verbosity of output depends on whether [debug mode](Debug-and-Tester-Modes#debug-mode) is enabled.

## Reporting Errors

Whenever possible, errors should be reported using the functions provided by Chyrp Lite; this ensures consistent presentation to visitors and minimum disruption if the error is recoverable. For unanticipated errors, Chyrp Lite's environment also provides default [Error](https://www.php.net/manual/en/function.set-error-handler.php) and [Exception](https://www.php.net/manual/en/function.restore-exception-handler.php) handlers.

### Error Functions

The following functions are available for reporting errors:

#### error()

The [`error()`](https://github.com/xenocrat/chyrp-lite/blob/master/includes/error.php) function is the backbone of error handling in Chyrp Lite. It will be called automatically if an error or exception is encountered, but it can also be called directly and supplied a HTTP error status code to be sent to the user-agent. This function will report the error on a pretty error page and then end execution immediately, so it’s best avoided for recoverable errors.

#### Flash::warning()

For recoverable errors you can use the [__Flash__](https://github.com/xenocrat/chyrp-lite/blob/master/includes/class/Flash.php) class to display a warning to the user. Chyrp Lite generally tries to use flashes to report errors encountered on the visitor-facing blog pages. You’ll see Flash being used a lot in [__MainController__](https://github.com/xenocrat/chyrp-lite/blob/master/includes/controller/Main.php), for example.

#### show_403()

This [helper function](Introduction-to-Helpers#routing) is a shortcut to return error 403: Forbidden. If the visitor is accessing a blog page, this function will attempt to display the error message in a template provided by the current theme.

#### show_404()

This [helper function](Introduction-to-Helpers#routing) is a shortcut to return error 404: Not Found. If the visitor is accessing a blog page, this function will attempt to display the error message in a template provided by the current theme.

## Analysing Errors

In debug mode, the following behaviours support analysis of errors:

### Backtraces

A backtrace will be captured and enumerated on the pretty error page displayed by `error()`.

### Logging

Failure states will be logged to the file _error\_log.txt_ in the install directory.

## Triggering Errors

In production mode, errors of level `E_NOTICE` and `E_USER_NOTICE` will be ignored, meaning that you can use the following code to trigger errors that are reported only in debug mode:

    trigger_error("Foobar!", E_USER_NOTICE);
