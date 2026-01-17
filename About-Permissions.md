Chyrp Lite has a very fine-grained permissions system that allows you to assign your blog's users to groups and give each group a different set of abilities.

## Administration

Although a fresh install of Chyrp Lite comes with a group named "Admin", there's really nothing special about this group – the "Admin" group is created with some permissions that other groups don't have, but you can create many groups that have some or all of the permissions you might think of as belonging to an administrator.

## Visitors

All visitors to your blog who have not logged in are assigned to the guest group. Chyrp Lite comes with the guest group set to a group named "Guest" that has permission to view the site but nothing more. If you want visitors to be able to do more than just view your site, you can add permissions to your guest group.

## Posts

As well as the status options of draft, public, private, and scheduled, a post can be set to a status that makes it visible only to a specific group of users. When writing or editing a post, the status selector will list all your currently configured user groups as options for your target audience.

## Uploads

Chyrp Lite does not track the ownership of uploaded files. A file uploaded by a user can be viewed in the administration console and added to blog posts and pages by all users with the __View Uploads__ permission.

Uploaded files are not protected from unauthorized visitor access; this allows Chyrp Lite to cache these files very aggressively, thus reducing the amount of data that has to be transmitted for each visitor request. In a default installation of Chyrp Lite, the only protection that prevents unauthorized access of uploaded files is "security by obscurity", which means that a visitor would have to guess the name of a file to be able to access it.

If you do want to secure uploaded files, Chyrp Lite provides the following [trigger](Introduction-to-Triggers) call and filter to enable this:

Trigger Name      | Type   | Description
----------------- | ------ | -----------
`uploaded`        | Filter | Allows the access URL for an uploaded file to be modified at runtime.
`serve_thumbnail` | Call   | Called before an image file is served in _thumbnail.php_.
`serve_download`  | Call   | Called before a file download is served in _download.php_.

## What about modules?

Modules have no way to tell which groups of users you've created that you want to be treated as administrators, so when a module adds some new permissions you must grant those permissions manually to the groups that need them. A module that adds permissions will usually remind you to update the permission settings for each group when it is enabled.

If you enable a module and don't see the additional features you expected, the first troubleshooting step is to check if there are new permissions to be granted to your groups. For example, enabling the Comments module adds several new permissions, some of which you probably want many of your visitors to have ("Add Comment", "Edit Own Comments") and some you want only a trusted few to have ("Edit Comments", "Delete Comments").

## Default permissions set

Here is the default set of permissions.

- Change Settings
- Toggle Extensions
- View Site
- View Private Posts
- View Scheduled Posts
- View Drafts
- View Own Drafts
- Add Posts
- Add Drafts
- Edit Posts
- Edit Drafts
- Edit Own Posts
- Edit Own Drafts
- Delete Posts
- Delete Drafts
- Delete Own Posts
- Delete Own Drafts
- View Pages
- Add Pages
- Edit Pages
- Delete Pages
- Add Users
- Edit Users
- Delete Users
- Add Groups
- Edit Groups
- Delete Groups
- Import Content
- Export Content
- View Uploads
- Add Uploads
- Edit Uploads
- Delete Uploads