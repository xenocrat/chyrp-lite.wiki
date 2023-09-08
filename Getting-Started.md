## Requirements

* [PHP 8.0+](https://www.php.net/supported-versions.php) with default extensions ([Session](https://www.php.net/manual/en/book.session.php), [JSON](https://www.php.net/manual/en/book.json.php), [Ctype](https://www.php.net/manual/en/book.ctype.php), [libxml](https://www.php.net/manual/en/book.libxml.php), [SimpleXML](https://www.php.net/manual/en/book.simplexml.php))
* [Multibyte String](https://www.php.net/manual/en/book.mbstring.php)
* [PDO](https://www.php.net/manual/en/book.pdo.php)
* MySQL 4.1+
* SQLite 3+
* PostgreSQL 10+

## Installation
You can install Chyrp Lite in three steps:

1. If using MySQL, create a MySQL database with a username and password.
2. Download the [latest release](https://github.com/xenocrat/chyrp-lite/releases), unzip, and upload to your web server.
3. Run the installation process by visiting _install.php_ in your web browser.

## Upgrading
You can upgrade Chyrp Lite in six steps:

1. __Backup your database before proceeding!__
2. Download the latest version of Chyrp Lite.
3. Move your _uploads_ folder and _includes/config.json.php_ somewhere safe.
4. Overwrite your current version with the new one.
5. Restore your _uploads_ folder and _includes/config.json.php_.
6. Run the upgrade process by visiting _upgrade.php_ in your web browser.