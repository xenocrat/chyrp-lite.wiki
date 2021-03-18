There are four types of extensions: [modules](Glossary-of-Terms#module), [feathers](Glossary-of-Terms#feather), [themes](Glossary-of-Terms#theme), and [translations](Glossary-of-Terms#localization). Many useful extensions come bundled with Chyrp Lite, and you can also create your own.

## Installing Extensions
Installation varies slightly depending on what type of extension you are installing.

### Installing Feathers
1. Download and unzip the feather.
2. Upload the feather's containing folder into the _feathers_ folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Extend__ tab, and then the __Feathers__ sub tab.
5. Find the feather in the list and click the __Enable__ button.

You can now use the feather by navigating to the __Write__ tab and choosing the feather you uploaded.

### Installing Modules
1. Download and unzip the module.
2. Upload the module's containing folder into the _modules_ folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Extend__ tab.
5. Find the module in the list and click the __Enable__ button.

The module is now installed and is ready for action. Keep in mind that some modules may conflict with each other if they do similar tasks. If a module conflicts with another module that is enabled, the conflict will be reported beneath the module's description.

### Installing Themes
1. Download and unzip the theme.
2. Upload the theme's containing folder into the _themes_ folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Extend__ tab, and then the __Themes__ sub tab.
5. Find the theme you wish to select and click on the __Select__ button.

### Installing Translations
1. Download and the translation.
2. Upload the _.mo_ file to the _includes/locale/[subfolder](Introduction-to-Translations#setting-the-locale)/LC\_MESSAGES_ folder.
3. Open your web browser and navigate to your Chyrp Lite administration console.
4. Click on the __Settings__ tab, and change the __Language__ option.

If you would like to create a translation for Chyrp Lite, please see [Introduction to Translations](Introduction-to-Translations).

## Bundled Extensions
The following extensions are bundled with Chyrp Lite:

### Bundled Feathers

Name | Description
-------- | -----------
Audio | A feather for audio.
Link | Link to other sites and add an optional description.
Photo | Upload and display an image with a caption.
Quote | Post quotes and cite sources.
Text | A basic text feather.
Uploader | Upload files and make them available for visitors to download.
Video | A feather for video.

### Bundled Modules

Name | Description
-------- | -----------
Cacher | Caches pages, drastically reducing server load.
Cascade | Adds ajax-powered infinite scrolling to your blog.
Categorize | Categorize your posts.
Comments | Adds commenting functionality to your posts, with pingback support.
Easy Embed | Embed a video in your blog content by pasting its URL surrounded by `<!--` and `-->`.
Syntax Highlighting | Adds syntax highlighting to nested `<pre><code>` blocks.
Lightbox | A lightbox for your images.
Likes | Allow users to "like" a post.
MAPTCHA | Ask users to solve simple mathematics problems to prevent spam.
MathJax | A JavaScript display engine for mathematics.
Migration Assistant | Enables import from Wordpress, MovableType, TextPattern, and Tumblr.
Post Views | Counts the number of times your posts have been viewed.
Read More | Add "…more" links to your blog index by typing `<!--more-->` or `<!--more custom text-->` in your posts.
Rights | Adds post options for attribution and assigning intellectual property rights.
Sitemap Generator | Creates a _sitemap.xml_ file on your server to help search engines index your blog.
Tagginator | Adds tagging functionality to posts.
Pingable | Register pingbacks from blogs that link to yours.

### Bundled Themes

Name | Description
-------- | -----------
Blossom | The default theme provided with Chyrp Lite.
Sparrow | An unobtrusive tumbleblog theme for Chyrp Lite.
Topaz | A minimalist responsive theme for Chyrp Lite.
Umbra | A dark tumbleblog theme for Chyrp Lite.

### Bundled Translations

Language | Translates all bundled components?
-------- | -----------
Arabic | No
German | No
Italian | Yes
Simplified Chinese | Yes
