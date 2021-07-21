## Requirements

* [PHP](https://www.php.net/supported-versions.php) with default extensions ([Session](https://www.php.net/manual/en/book.session.php), [JSON](https://www.php.net/manual/en/book.json.php), [Ctype](https://www.php.net/manual/en/book.ctype.php), [libxml](https://www.php.net/manual/en/book.libxml.php), [SimpleXML](https://www.php.net/manual/en/book.simplexml.php))
* MySQL:
  - MySQL 4.1+
  - [MySQLi](http://php.net/manual/en/book.mysqli.php) or [PDO](http://php.net/manual/en/ref.pdo-sqlite.php)
* SQLite:
  - SQLite 3+
  - [PDO](http://php.net/manual/en/ref.pdo-sqlite.php)
* PostgreSQL:
  - PostgreSQL 10+
  - [PDO](http://php.net/manual/en/ref.pdo-sqlite.php)

## Installation
You can install Chyrp Lite in three steps:

1. If using MySQL, create a MySQL database with a username and password.
2. Download the [latest release](https://github.com/xenocrat/chyrp-lite/releases), unzip, and upload to your web server.
3. Run the installation process by visiting _install.php_ in your web browser.

## Upgrading
You can upgrade Chyrp Lite in six steps:

1. __Backup your database before proceeding!__
2. Download the latest version of Chyrp Lite.
3. Copy your config file from _includes/config.json.php_ to somewhere safe.
4. Overwrite your current version with the new one, making sure to retain your _uploads_ folder.
5. Restore your config file to _includes_.
6. Run the upgrade process by visiting _upgrade.php_ in your web browser.