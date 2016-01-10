Chyrp Lite isn't complete without activating a few extensions. Many useful extensions come bundled with Chyrp Lite, and you can also create your own extensions or download extensions created by other users.

##Installing Extensions
To install extensions, you have to determine what type of extension it is. It can be a [module](Glossary-of-Terms#module), a [feather](Glossary-of-Terms#feather), a [theme](Glossary-of-Terms#theme), or a [localization](Glossary-of-Terms#localization). There's a different setup process for each type.

### Feathers
Feathers allow Chyrp Lite to support different types of content in blog posts.

1. Download and unzip the feather
2. Upload the feather to the _feathers_ folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Extend__ tab, and then the __Feathers__ sub tab.
5. Find the Feather you wish to install and click the __Enable__ button.

You can now use the feather by navigating to the Write tab and choosing the feather you uploaded.

### Modules
Installing modules is quick, easy, and painless with Chyrp Lite. They add extra functionality to Chyrp.

1. Download and unzip the module.
2. Upload the module to the __modules__ folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Extend__ tab.
5. Find the Module you wish to install and click the __Enable__ button.

The module is now installed and is ready for action. Keep in mind that some modules may conflict with each other if they do similar tasks. If a module conflicts with another module that is enabled, the conflict will be reported beneath the module's description.

### Themes
Chyrp Lite makes applying themes to your blog easy. With a single click you can change the look of your blog.

1. Download and unzip the theme.
2. Upload the theme to the _themes_ folder. Make sure that it is contained in its own folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Extend__ tab, and then the __Themes__ sub tab.
5. Find the theme you wish to select and click on the __Select__ button.

### Localization
Chyrp Lite is multilingual! If your first language isn't English, you can apply a new localization to Chyrp to make it speak your language.

1. Download and the localization.
1. Upload the _.mo_ file to the _includes/locale_ folder.
1. Open your web browser and navigate to your Chyrp Lite administration console.
1. Click on the __Settings__ tab, and change the __Language__ option.

If you would like to create a translation for Chyrp Lite, you can use the template files provided to do a translation using any `gettext`-compatible software such as [Poedit](http://poedit.net). Save your compiled translation with a file name beginning a two-letter [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code followed by an underscore ("_") and then a two-letter [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) language code, for example "en_US.mo".