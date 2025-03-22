[Modules](Anatomy-of-a-Module) are the most powerful and general-purpose of the four types of [extensions](Extensions), but a module does not have to be complicated for it to be useful. This article will teach you how to make a very simple module that greets the user with a message when they log in to your site.

## The Basics
The bare minimum required to make a functioning module is this: a sub-directory located in your installation's _modules_ directory containing a PHP file with a matching name. For this example, we will create a directory named _my\_awesome\_module_ that contains a file named _my\_awesome\_module.php_. The contents of the file are as follows:

    <?php
        class MyAwesomeModule extends Modules {
            public function user_logged_in(
            ) {
                Flash::notice(__("Hello!", "my_awesome_module"));
            }
        }
    

The most important thing to note in this file is that it extends the `Modules` class with a class named after the file and its containing directory (using [camelization](Introduction-to-Helpers#string-manipulation) rules). The class has only one public function; this is a [trigger](Introduction-to-Triggers) responder that will be executed when the user logs in and the call "user_logged_in" is triggered. The function uses Chyrp Lite's [Flash](Glossary-of-Terms#flash) class to display a notice to the user; the notice is defined using the [`__()`](Localizing-Extensions#__text-domain) helper that will translate the greeting into the blog's chosen language if our module has a suitable translation file installed (more on that below).

Here's the structure of our module:

* _modules_
    * _my\_awesome\_module_
        * _my\_awesome\_module.php_

That's all we need to make the most basic module, but we can add some niceties.

## The Niceties
We can add a file named [_info.php_](Anatomy-of-info.php-Files#modules) to our module's directory. This is a PHP file that contains metadata about our module, some of which will be displayed when the module is listed in the admin console. The contents are as follows:

    <?php
    return array(
        "name"          => __("My Awesome Module", "my_awesome_module"),
        "url"           => "http://example.com/",
        "version"       => "1.0",
        "description"   => __("Greetings, user!", "my_awesome_module"),
        "author"        => array(
            "name"      => "Anonymous Coward",
            "url"       => "http://myhomepage.com/"
        )
    );

This file is particularly useful if you plan to distribute your module for other people to use. The other nicety that can be useful for distribution is a [.pot](Introduction-to-Translations#translation-domains) file. The .pot file is a template that can be used to create translation files for your module. To generate one of these, first you need to create the directory structure to contain it:

* _modules_
    * _my\_awesome\_module_
        * _my\_awesome\_module.php_
        * _info.php_
        * _locale_
            * _en\_US_
                * _LC\_MESSAGES_
                    * (empty)

Now you can visit the URL _\[your domain\]/\[chyrp path\]/tools/gettext.php_ in your web browser to scan the installation and create .pot files for all translated strings. Once this is done you will find a new file in your module:

* _modules_
    * _my\_awesome\_module_
        * _my\_awesome\_module.php_
        * _info.php_
        * _locale_
            * _en\_US_
                * _LC\_MESSAGES_
                    * _my\_awesome\_module.pot_

Modules can do much more than we've seen here, but this should get you started!