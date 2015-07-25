Themes, feathers, and modules must have an accompanying `info.php` file present in the extension's folder to provide metadata about the extension. The file is used to store attribution, version, and other information that is presented to blog administrators. Chyrp Lite will `include info.php` files when scanning and initializing extensions.

The return value is an array containing the extension metadata; returning empty arrays or any other object type will cause the extension to be passed over.

At the discretion of the extension author, metadata strings can be localised using the [`__()`](Localizing-Extensions#__text-domain) helper function. Chyrp Lite will attempt to load an appropriate translator from the extension's *locale* folder prior to scanning.

## Modules

    <?php
    return array(
        "name"          => __("My Module", "my_module"),
        "url"           => "http://example.com/",
        "version"       => 1.0,
        "description"   => __("Lorem ipsum dolor sit amet, consectetuer adipiscing elit.", "my_module"),
        "author"        => array(
            "name"      => "Anonymous Coward",
            "url"       => "http://myhomepage.com/"),
        "conflicts"     => array(
                           "his_module"),
        "dependencies"  => array(
                           "my_other_module"),
        "notifications" => array(
                           __("This message is shown when they enable my module.", "my_module"),
                           __("So is this.", "my_module")),
        "confirm"		=> __("Do you want to delete all the whatnot that My Module created?", "my_module"),
        "uploader"      => true
    );

An example _info.php_ file for modules can be seen above. `notifications`, `conflicts`, `dependencies`, `confirm`, and `uploader` are all optional.

`conflicts` is an array of modules (based on their directory name) that this module conflicts with. The user will be warned on the Extend page about conflicts a module has with any enabled modules. `uploader` tells Chyrp Lite this module offers some kind of file upload facility. `dependencies` is an array of modules that must be installed and enabled for this module to function.

## Feathers

    <?php
    return array(
        "name"          => __("Snufflupugus", "my_feather"),
        "url"           => "http://example.com/",
        "version"       => 1.0,
        "description"   => __("Lorem ipsum dolor sit amet, consectetuer adipiscing elit.", "my_feather"),
        "author"        => array(
            "name"      => "Anonymous Coward",
            "url"       => "http://myhomepage.com/"),
        "notifications" => array(
                           __("This message is shown when they enable my feather.", "my_feather"),
                           __("So is this.", "my_feather")),
        "confirm"		=> __("Do you want to delete all the whatnot the Snufflupugus feather created?", "my_feather"),
        "uploader"      => true
    );

An example _info.php_ file for feathers can be seen above. `notifications`, `confirm`, and `uploader` are optional. `uploader` tells Chyrp Lite this feather offers some kind of file upload facility.

## Themes

    <?php
    return array(
        "name"        	=> __("Awesome!", "my_awesome_theme"),
        "url"         	=> "http://example.com/",
        "version"     	=> 1.0,
        "description" 	=> __("My awesome theme for Chyrp Lite.", "my_awesome_theme"),
        "author"      	=> array(
            "name"    	=> "Anonymous Coward",
            "url"     	=> "http://myhomepage.com/"),
        "type"          => "text/html"
    );

An example _info.php_ file for feathers can be seen above. `type` is optional and defaults to "text/html".