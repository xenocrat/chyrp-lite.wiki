Chyrp Lite isn't complete without activating a few extensions. Several useful extensions come bundled with Chyrp Lite, and you can also find extensions for Chyrp made by the Chyrp community at [http://chyrp.net/extend](http://chyrp.net/extend).

##Installing Extensions
To install extensions, you have to determine what type of extension it is. It can be a __module__, a __feather__, a __theme__, or a __localization__. There's a different setup process for each type.

### Feathers
Feathers add new post types to Chyrp Lite. Post types determine what kind of media you can display in your blog.

1. Download and unzip the feather
2. Upload the feather to the `feathers/` folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the *Extend* tab, and then the *Feathers* sub tab.
5. Find the Feather you wish to install and click the *Enable* button.

You can now use the feather by navigating to the Write tab and choosing the feather you uploaded.

### Modules
Installing modules is quick, easy, and painless with Chyrp Lite. They add extra functionality to Chyrp.

1. Download and unzip the module.
2. Upload the module to the `modules/` folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the *Extend* tab.
5. Find the Module you wish to install and click the *Enable* button.

The module is now installed and is ready for action. Keep in mind that some modules may conflict with each other if they do similar tasks. Any conflicts with enabled modules will be indicated on the Modules page of the admin panel.

### Themes
Chyrp Lite makes applying themes to your blog easy. With a single click you can change the look of your blog.

1. Download and unzip the theme.
2. Upload the theme to the `themes/` folder. Make sure that it is contained in its own folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the *Extend* tab, and then the *Themes* sub tab.
5. Find the theme you wish to select and click on the *Select* button.

### Localization
Chyrp Lite is multilingual! If your first language isn't English, you can apply a new localization to Chyrp to make it speak your language.

1. Download and unzip the localization.
1. Upload the `.mo` file to the `includes/locale/` folder. You don't need anything else for the translation to work.
1. Open your web browser and navigate to your Chyrp Lite administration console.
1. Click on the __Settings__ tab, and change the __Language__ option to the language you just uploaded.

If you would like to create a translation for Chyrp Lite, you can use the template files provided to do a [translation](http://en.wikipedia.org/wiki/Gettext#Translating) using any `gettext`-compatible software such as [Poedit](http://poedit.net). Save your compiled translation with a file name that conforms to [RFC 1766](http://tools.ietf.org/html/rfc1766), for example "en-US.mo".