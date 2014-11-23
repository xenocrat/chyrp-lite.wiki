## Requirements
These are the earliest versions of the services with which Chyrp Lite has been tested:

* PHP 5 >= 5.3.2
* MySQL:
  - MySQL 4.1+
* SQLite:
  - SQLite 3+
  - PDO

## Installation
You can install Chyrp Lite in four steps:

1. If using MySQL, create a MySQL database with a username and password.
2. Download the [latest release](https://github.com/xenocrat/chyrp-lite/releases), unzip, and upload to your web server.
3. Open your web browser and navigate to where you uploaded Chyrp Lite.
4. Follow through the installer at __index.php__.

That's it! Chyrp Lite will be up and running and ready for you to use.

## Upgrading
Chyrp Lite will tell you when a new version is available. You can update in eight steps:

1. Download the latest version of Chyrp Lite.
2. Copy your config file from `/includes/config.yaml.php` to somewhere safe.
3. Disable any thrid-party Modules/Feathers that are installed.
4. Overwrite your current Chyrp installation files with the new ones, making sure to retain your __uploads__ folder.
5. Restore your config file to `/includes/`.
6. Run the upgrade process by navigating to __upgrade.php__.
7. Re-enable your Modules/Feathers.
8. Run the upgrade process again to run any Module/Feather upgrade tasks.
