This wiki contains details of the temporary project for improving the Joomla Media Manager. This project is a clone of https://github.com/joomla-projects/media-manager-improvement and its commits are meant to be merged back into that original repository.

- [Guidelines](Guidelines.md) - some notes on standards, plus procedure of setting up this Joomla project.

## Current
This is not a "new" Media Manager but rather a cleanup. Currently the clone contains the following:

- Plugin events: Also see the following repos:
    - https://github.com/yireo/plg_media_example
    - https://github.com/yireo/plg_media-editor_example
- Item views: Preview of PDF, image, video
- Improved navigation tree
- Preliminary support for FlySystem
- Database entries for media
- Drag & Drop behavior
- Create subfolders automatically ("folder1/folder2/folder3")

#### Media Editor
Following the example of https://github.com/yireo/plg_media-editor_example, a real life plugin needs to be developed, that allows people to manipulate images in a good way. Ideally this would be some kind of reusable *vanilla* javascript plugin that can easily be implemented.

- All media types (`pdf`, `video`, `image`)
- Image specific (`image`): Rotating-scaling (image cropper), filtering (image filters),

*Involved: Jisse Reitsma, Elmar Plantenga, Dimitris Grammatikogiannis*

## Pending (short term)

### General
- Update wiki for Media Editor plugin (Jisse Reitsma)
- ~~Update project with Joomla 3.6.0 (Peter Martin, Roland Dalmulder)~~
- ~~Error COM_MEDIA_ERROR_NO_FILE_IN_DB when loading new images (Jisse Reitsma)~~

### Categories
To implement various other features (access, meta-data, FlySystem) it would be ideal to have a virtual layer for managing things. We have decided to use the existing category system - one way or the other. This will change fundamentals of the current modelling.

Also, the GUI for managing specific categories (Edit Category) will need to include filesystem-specific attributes.

*Involved: Marco Dings, Jisse Reitsma, Allon?*

### Media Type
The new setup allows for the introduction of new types. The types `pdf`, `video` and `image` have already been incorporated, but the idea is to also work on `svg` support because it is the most complex and needs to be most flexible. It is a perfect test-case to see if things are working as they should. Other cases are responsive images (`<picture>`, `srcset`).

- Item parameters (how to build the SVG in frontend)
- JLayout specific for 1 item
- ACL support per item / per upload
- Possible formats: Audio, Virtual Reality, Panorama
- Possible external formats (Youtube, Vimeo, Slideshare)

*Involved: Marco Dings, Jisse Reitsma*

### Database
For each item (image, pdf or whatever) in the filesystem, a database record is created. This works, but some more things need to be fixed:

- Virtual images: Output image using PHP streaming
- Additional fields for ACLs, parameters, Versioning, etc
- Cleaning up old records for deleted files (via a button)
- Upload new files via FTP and synchronize database (via a button)

*Involved: Jisse Reitsma, Niels Nübel, Marco Dings, Peter Martin*

### Flysystem
Add preliminary Flysystem support: Currently the new setup includes "preliminary support" for FlySystem, meaning that there is an interface `MediaModelFileAdapterInterfaceFlysystem` that is kept in sync with the FlySystem adapter `AdapterInterface` and which is used by the `com_media` component.

Other actions on images also need to be integrated, for instance image manipulation using libraries like Imagine. The current `File` model would need to have a proxy to make the right callbacks into the right library.

- Create new OOP based alternative for `JFile` (https://github.com/joomla-framework/filesystem)
- A brainstorm on the consequences of FlySystem on the current table layout

Also see "Long term".

*Involved: Jisse Reitsma, Marco Dings, Niels Nübel, Allon*

### JavaScript-based item views
The current draft of the item view shows a preview of the file at hand (for instance image previews, or a PDF viewer, or a `<video>` tag). Editing images is done via Media Editor Plugins. However, when editing a single image with multiple Media Editor Plugins, the file is stored to the filesystem every time again and again. Better would it be to refactor this into reusage of a `<canvas>`, which also brings in the possibility to daisy-chain Media Editor Plugins.

To implement this, plugins that are chainable will have a protected variable `$chainable` and will be moved to a subpanel on the right.

*Involved: Dimitris Grammatikogiannis*

### Tree navigation
The original MVC structure of navigating through files has been revamped, replacing for instance IFRAMEs with AJAX calls. There are still some pending features to mark the functionality as stable:

Current issues:
- ~~Delete button is broken~~
- ~~Upload has not yet been tested~~
- ~~Create Folder has not yet been tested~~
- Drag & Drop file upload (using HTML5 drag & drop)
- ^C, ^V File upload
- Search Tools (Filter images)
- Lazy loading of images
- Large images slow down speed too much. Either set maximum or autocreate thumbnails

*Involved: Dimitris Grammatikogiannis, Jisse Reitsma, Roland Dalmulder, Niels Nübel*

### Fix modal popup
The current work has broken the functionality of the modal popup to insert images into other components (like `com_content`). This needs to be fixed and possibly improved.

- ~~Restore original functionality~~
- Add ACL support to limit uploads per media type (example: `svg`)

*Involved: Jisse Reitsma, Christiaan Klatte*

### Search page
A search page where the user can search for images throughout the full system.

- Add a search page
- Add filters for the search

*Involved: Roland Dalmulder*

### Webdesign cleanup
Numerous HTML elements have gotten `style` attributes during the process of refactoring. All styling needs to be moved to CSS (and LESS?), all `style` attributes should be removed from HTML and in general, better styling needs to be applied.

*Involved: Christiaan Klatte*

### Enhance upload features
When uploading new files, there should be a plugin event `onMediaUpload` that then could be used for various tasks. By default, there would be a task that allows the current file to be stored under a new filename (using incremental aliases, in other words `myfile.png` and `myfile-1.png`). The original `JForm` XML field definition - used to upload the file - also is able to contain its own XML attributes (for instance `filters`) which is then forwarded as an additional parameter to the plugins. This will allow automatic filters to be applied to new uploads.

- Incremental file aliasing
- Media Manager upload events
- JForm XML instructions

*Involved: Dimitris Grammatikogiannis*

### Testing script for subcategories
A PHP script (CLI) would need to be created to generate dummy `com_media` subcategories (with or without corresponding folders) containing dummy images. This script will then be used for benchmarking the Media Manager under heavier loads - both for performance and usability.

*Involved: Christiaan Klatte, Peter Martin*

### Testing
Well, testing everything.

*Involved: Rene Kreijveld, Elisa Foltyn, Joris Stolker, Wilco Alsemgeest*

## Pending (long term)

### FlySystem
Implement support for FlySystem, to add support Dropbox, S3 / AWS, Google Drive. This requires a solid OOP approach of file handling. This will raise requirements to PHP 5.6.

*Involved: Marco Dings, Jisse Reitsma*

### Other ideas / issues
- ~~Check Ark Media Manager for example~~
- Herman Peeren created some kind of plugin (unconfirmed, link?)
- Move various classes from `com_media` to namespaced Joomla Framework classes
- Autoselect image on upload (https://issues.joomla.org/tracker/joomla-cms/9695)
- Support filenames with UTF-8 characters (https://issues.joomla.org/tracker/joomla-cms/9256)
- Decide what to do with filenames with funky characters, think of spaces, slashes and extended characters
- Multi-lingual images
- Friendlier feedback on server upload settings??? (https://issues.joomla.org/tracker/joomla-cms/8938)
- Override files and create folders in popup window (https://issues.joomla.org/tracker/joomla-cms/5795)
- Load CSS for popup window properly in frontend (https://issues.joomla.org/tracker/joomla-cms/5790)
- ~~Drag and drop support in files view~~

## Preview
You can checkout this project by using this repo to checkout your sources directly. Alternatively, you can also use the site I have setup. Mail jisse@yireo.com for backend access:
http://joomlamediamanager.yireo-dev.com/administrator/

## History
- Original PR by Buddhima
- Code sprint of Peter van Westen en Jisse Reitsma (mid 2015, FAILED)
- Code sprint of Dimitris Grammatikogiannis and Jisse Reitsma (current)
- Google Summer of Code: Abu Huraira Bin Aman ([GSOC](https://docs.joomla.org/GSOC_2016_Project_Ideas))

## Other points
- Proposal for help from [@pulsarinformatique](https://github.com/pulsarinformatique)