Modules are the most powerful and general-purpose of the four types of [extensions](Extensions), but a module does not need to be complicated to be useful. This article will teach you how to make a very simple module that greats the user with a message when they log in.

## The Basics
The bare minimum required to make a functioning module is this: a sub-directory in your installation's _modules_ directory containing a PHP file with a matching name; for this example, we will create a directory named _my_awesome_module_ that contains a file named _my_awesome_module.php_. The contents of the PHP file will be as follows:

    <?php
        class MyAwesomeModule extends Modules {
            public function user_logged_in() {
                Flash::notice(__("Hello!", "my_awesome_module"));
            }
        }
    

The most important thing to note in this file is that it extends the Modules class with a class named after the file and containing directory (using camelization rules).