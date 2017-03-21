## TL&DR

Create an mediamanager for that lives up to today’s users expectations in handling images for websites. The mediamanager should be extensible as for workflow, actions/transformation on media and also for supported mediatypes.

This wiki contains details of the project for improving the Joomla Media Manager.

## Milestones
Different people have different visions for the new media manager. To have a roadmap which is realistic, we assigned the most needed features to the 3.8 Joomla minor release. The ones, which will transform the media manager into a document management system, like ACL or categories and the ones which are more like “nice to have”, are pushed back to the next Joomla major versions.
It will be very possible that some new features will appear over time or that we move defined ones to another Joomla release.

### Joomla 4.0 (milestone 1)
#### Drag and drop
Upload multiple media files through file upload, drag and drop or copy paste from clipboard into the actual folder. The progress should be visualized as well.

#### Improve UI
The user interface should become more modern.
- It will be possible in the tree view to drag and drop folders and files between folders.
- Show file meta information of the media in the preview.
- Rename file.
- Save last position in the folder tree.

#### Image editing
Opening an image should allow the following editing features:
- Crop
- Resize
- Rotate

The different actions will be implemented through Joomla plugins.

#### SVG support (optional)
Allow to upload and view SVG files. As we need to consider all the security implications, this feature has an optional status.

### Joomla 4.x (milestone 2)

#### Move images folder to media
Moving the images folder to the media folder.

#### Cloud filesystems
It will be possible to integrate cloud filesystems like Dropbox, AWS or WebDAV as sources for media files. preferable trough plugins.

### Joomla 4.x

#### Home folder
A configuration setting which allows users from certain groups to only access their private home folder. Perhaps only in the media form field as a new setting.

#### Media integration
Media form fields should allow to not only pick images, also more media files like PDF or SVG documents.

#### Batch processing
Select images and execute some batch actions like resize or rename.

### Joomla 4.x
This features will have a big impact on the existing workflow of the media manager for the end user. It needs some deeper research and pre informing the community.

#### Database abstraction
The media files will be abstracted as database entries and the folder structure is visualized through categories. It’s a virtual layer above the (cloud)file system.

#### ACL
ACL should be implemented so admins can define who can manipulate and view the media files.

#### File statistics
Determine the usage of media files within Joomla.

#### Language associations
It is now possible to associate articles, the same should be possible with media files and their categories.

#### Search
Searching for media files in the default Joomla search and smart search.

#### Tagging
Tagging files with Joomla’s tagging extension.

## [Guidelines](Guidelines)
Some notes on standards, plus procedure of setting up this Joomla project.
