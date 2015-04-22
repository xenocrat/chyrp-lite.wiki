This article will guide you through the process of installing Chyrp Lite on your web server, logging in to your blog for the first time and making your first blog post. We'll be installing Chyrp Lite on the classic LAMP environment - Linux, Apache, MySQL, PHP.

## Building Your Blog

Download the latest [stable release of Chyrp Lite](https://github.com/xenocrat/chyrp-lite/releases). Once the download is complete expand the ZIP archive. You'll find a new folder named _chyrp-lite-XXXX.XX.XX_ on your computer. Before we proceed, open the folder and read the files _COPYING_ and _README.markdown_ (both are plain text files) to ensure you understand the software licence and that your web server meets the [minimum requirements](Requirements-and-Procedures) for Chyrp Lite.

### Upload the Files

Chyrp Lite can be installed in your server's [web root directory](http://httpd.apache.org/docs/current/mod/core.html#documentroot) or in a subdirectory of your choice. The web root is the directory containing the HTML file your server will display if a visitor goes to `http://www.yourdomain.com/` in a web browser. We'll be installing Chyrp Lite in a subdirectory named _chyrp_.

1. Via FTP or your preferred method, Create a _chyrp_ directory in your server's web root directory.
2. Upload the contents of the _chyrp-lite-XXXX.XX.XX_ folder on your computer to the _chyrp_ directory on your server.
3. Delete the following files, which are not needed:
  * COPYING
  * AUTHORS
  * README.markdown
  * gettext.rb
  * sanitize.py
  * setuptx.py
  * tester.rb
  * triggers.rb
  * triggers_list
  * update_gettext

### Create a Database

Chyrp Lite stores your blog posts in a database. Before we set up Chyrp Lite we need to create a database on the server. For this guide, we'll be creating a MySQL database. We will also create a new database user. A username and password is required for anyone wishing to access the database, and these credentials are distinct from any other usernames and passwords you might use to access your web server or to log in to Chyrp Lite.

The process of creating a new database is different depending on your administration environment, so you will need to read the appropriate documentation to learn the exact steps. Two common environments are [CPanel](http://cpanel.net/) and [phpMyAdmin](http://www.phpmyadmin.net/). These are the actions you need to perform:

1. Create a new MySQL database and make a note of the name you give it.
2. Add a user to your new database, and note the username and password.

### Install Chyrp Lite

Open your favourite desktop or mobile web browser. In your browser's address bar, type `http://www.yourdomain.com/chyrp/` to get started. You'll be greeted with Chyrp Lite's super simple installer:

[![A screenshot of Chyrp Lite's super simple installer](images/install_lo-res.png)](images/install_hi-res.png)

If Chyrp Lite discovers any problems that will prevent installation, error messages will be displayed at the top of this page. For each problem, Chyrp Lite will usually suggest a remedy; perform the actions and then reload this web page in your browser until Chyrp Lite has no more complaints.

For example, you might be asked to create a [`.htaccess`](http://httpd.apache.org/docs/current/howto/htaccess.html) file in your _chyrp_ directory containing some specific content; this is literally a plain text file named ".htaccess" that the Apache software will discover and use to configure certain aspects of your website. If you are asked to [`CHMOD`](http://en.wikipedia.org/wiki/Chmod) a directory, this means you must adjust the permissions for that directory. Often you'll be asked to set the permissions so that all users have full permission to read, write, and execute.

Now we have everything in place, it's time to install Chyrp Lite.

1. Enter the information for your database.
2. Enter a name and description for your blog.
3. Tell Chyrp Lite what time zone it's in.
4. Set up an administrative user account.
5. Click __Install!__

If all goes well, you have a blog! Next we'll visit your site and log in to the administration console. But first, follow the very good security advice given to you: visit your web server and delete the file `install.php` from the _chyrp_ directory.

## Using Your Blog

Click the button __Take me to my site!__ and your blog's index will load in the web browser. It's looking a little sparse right now. The default theme, [_Blossom_](Theme-Gallery#blossom), provides a sidebar on the page with a __Log in__ option.

1. Click the __Log in__ hyperlink to be taken to a log-in page.
2. Enter the admin username and password you set up on the install page.
3. Click the __Log in__ button.

You'll be taken back to the blog's index, but now things look a bit different: some new features have appeared on the page. In the sidebar you'll now find an __Admin__ option.

The admin account is the first registered user of your blog, and has full access to make changes to the blog's content and settings. You can create additional user accounts later if you wish, and you can allow or disallow the option for visitors to register as well.

### The Administration Console

Let's go to the admin console and take a look around. On the index page, you should see a hyperlink that appears only to admin users: __Admin__; click on this link to be taken to the admin console. The admin console is where you configure every aspect of your blog, and on arrival you'll be taken to the __Write__ page where you can write a new blog post.

### Write

[![A screenshot of the Write page](images/write_desktop_lo-res.jpg)](images/write_desktop_hi-res.jpg)

Since we're on the __Write__ page, let's write a blog post.

1. Give your blog post a __Title__, and write something witty in the __Body__ text area.
2. Click the __Publish__ button to create and publish your blog post.
3. You'll be taken to a new page containing your freshly posted blog entry.

### Extend

Let's return to the admin console and add some features to your blog. Visit the __Extend__ page of the admin console. Chyrp Lite can be easily enhanced with [four kinds](Extensions) of powerful extension: themes, Modules, Feathers, and translations. A bunch of Modules and Feathers are included with Chyrp Lite by default, and we'll enable two of these modules now.

[![A screenshot of the Modules page](images/modules_desktop_lo-res.jpg)](images/modules_desktop_hi-res.jpg)

On the __Extend__ page, ensure you are viewing the __Modules__ tab. The page is divided into two areas: on the left is a list of the active modules and on the right is a list of modules that are installed but not active. We will activate the Tagginator and the Cacher modules.

1. Locate the Tagginator module in the list of disabled modules.
2. Click the __Install__ button inside the Tagginator module to activate it.
3. Perform the same operation with the Cacher module.

Well done, you've extended Chyrp Lite! That was easy, wasn't it? The Tagginator module makes it possible for you to tag your posts with keywords or terms. The Cacher module will save a copy of the rendered pages viewed by your visitors, to speed up subsequent views and reduce the computational load on your web server.

If you switch to the __Feathers__ tab you'll see a similar interface to the one we just used. Feathers enable Chyrp Lite to support different types of content in blog posts. If you enable some of these Feathers and return to the __Write__ page, you'll notice a tab has been added for each type of blog post made possible by your newly activated Feathers.

Some modules when enabled will add new pages to the admin console or add new permissions that you can configure for each of your user groups.

### Explore

Start blogging and have fun! There are several more sections of the admin console we haven't explored, and you should investigate them now to become familiar and confident working with Chyrp Lite and creating content for your blog.