## Requirements

* PHP 5.3.2+
* MySQL:
  - MySQL 4.1+
  - [MySQLi](http://php.net/manual/en/book.mysqli.php) or [PDO](http://php.net/manual/en/ref.pdo-sqlite.php)
* SQLite:
  - SQLite 3+
  - [PDO](http://php.net/manual/en/ref.pdo-sqlite.php)

## Installation
You can install Chyrp Lite in four steps:

1. If using MySQL, create a MySQL database with a username and password.
2. Download the [latest release](https://github.com/xenocrat/chyrp-lite/releases), unzip, and upload to your web server.
3. Open your web browser and navigate to where you uploaded Chyrp Lite.
4. Run the installation process by visiting __install.php__ in your web browser.

That's it! Chyrp Lite will be up and running and ready for you to use.

## Upgrading
Chyrp Lite will tell you when a new version is available. You can update in six steps:

1. __Backup your database before proceeding!__
2. Download the latest version of Chyrp Lite.
3. Copy your config file from _includes/config.json.php_ to somewhere safe.
4. Overwrite your current version with the new one, making sure to retain your _uploads_ folder.
5. Restore your config file to _includes_.
6. Run the upgrade process by visiting __upgrade.php__ in your web browser.