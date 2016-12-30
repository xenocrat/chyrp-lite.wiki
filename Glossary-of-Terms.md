### Administration Console

A special area of your Chyrp Lite website only accessible by certain groups of privileged users. The admin console can be reached at the url _/admin/_ or via a navigation link in your chosen blog theme. The admin console allows you to change the configuration of your blog, manage posts, install extensions, and change your blog theme.

### Apache

A very popular and widely available flavour of web server software. [Apache](http://httpd.apache.org/) is usually deployed on a [Linux OS](#linux).

### AJAX

The name for [several techniques](http://en.wikipedia.org/wiki/Ajax_(programming)) that when combined enable Chyrp Lite to provide features such as inline post editing and infinite scrolling.

### Controller

Handler for URLs. The two built-in controllers are Main and Admin.

### Database

Chyrp Lite stores all your blog content in a [database](https://en.wikipedia.org/wiki/Database) file on your web server. When a visitor views a blog post, the content is retrieved from the database and inserted into the web page.

### Extensions

Add features that change the presentation or behaviour of your blog. There are four types of extension: [feathers](#feather), [modules](#module), [themes](#theme), and [translations](#localization).

### Feather

An extension that enables Chyrp Lite to support different types of content in blog posts. A feather can make it easier for you to add a certain content type to your blog posts and make it possible for your theme to render the posts in a way tailored to the content.

### Flash

Not to be confused with the browser plug-in of the same name, the Flash (as in “newsflash”) system is how Chyrp Lite delivers notifications to blog visitors. You will see a flash notification near the top of the web page after you take an action such as logging in or publishing a blog post.

### Group

Registered users of your blog can be categorised into different groups, with corresponding permissions.

### jQuery

A widely-used JavaScript library that comes bundled with Chyrp Lite. [jQuery](http://jquery.com/) enables many powerful scripting features and ensures compatibility with a wide variety of web browsers. Chyrp Lite can function without jQuery, but it's much nicer with it!

### JSON

A human-readable data serialization [format](http://www.json.org/) used by Chyrp Lite to store your blog's configuration and for importing/exporting users and groups.

### Leaf

Leaf is Chyrp Lite's [Twig](#twig) extension class. Leaf adds many useful functions and filters to the default set provided by the Twig template engine

### Linux

A Unix-like computer operating system. [Linux](http://www.linux.org/) is commonly used as a platform for hosting web server software.

### Localization

You can configure Chyrp Lite to display text in your preferred language by placing the necessary folder structure and translation files in the _includes/locale/_ folder of your installation and setting your preferred language in the administration console. Be aware that extensions will not be translated unless each extension also has a matching translation file in its own locale folder. 

### Markdown

A markup language designed to be easily readable as plain text.

### MetaWeblog
See [XML-RPC](#xml-rpc).

### Module

A package that extends the functionality of your Chyrp Lite install.

### MySQL

A database format. [MySQL](http://www.mysql.com) is one of two database formats [supported](Requirements-and-Procedures#requirements) by Chyrp Lite.

### Page

An article published separate from your blog content. Pages are similar to textual blog posts, but they do not appear in the blog index. Pages can be organised in a hierarchy – each page can have a "parent" page and multiple "children".

### Permissions

Things a group of users can do, such as adding or editing posts, adding drafts, etc.

### PHP

A widely used server-side scripting language. Chyrp Lite is written in [PHP](http://www.php.net).

### Post

An entry in your weblog. Each blog post is a discrete piece of content and can be viewed as part of the blog index or in isolation. Posts can include various media such as text, images, audio etc.

### Route

The logic that matches the URL requested by a visitor with the page where they want to go. Interlinked with the Controller.

### SQLite

A database format. [SQLite](https://sqlite.org) is one of two database formats [supported](Requirements-and-Procedures#requirements) by Chyrp Lite.

### Theme

An extension that can radically alter the presentation and behaviour of your blog. Themes use the [Twig](#Twig) template engine.

### Translation

See [localization](#localization).

### Trigger

A trigger is a function invoked by Chyrp Lite at a certain point in time. Triggers come in two flavours, calls and filters.

### Twig

Twig is Chyrp Lite's template engine. Your site's pages are constructed by processing one or more template files known as twigs.

### Web server
A computer connected to the internet that serves web pages to visitors on request, using [HTTP](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol). The term "web server" can refer to the computer hardware or to the software that is responsible for serving the web pages.

### XML-RPC

[XML-RPC](http://xmlrpc.scripting.com/default.html) allows you to do many blogging tasks remotely without having to visit your blog's website. Chyrp Lite implements a complete WordPress-compatible [MetaWeblog API](https://codex.wordpress.org/XML-RPC_MetaWeblog_API).