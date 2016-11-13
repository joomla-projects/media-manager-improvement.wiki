## TL&DR

Create an mediamanager for that lives up to today’s users expectations in handling images for websites. The mediamanager should be extensible as for workflow, actions/transformation on media and also for supported mediatypes

This wiki contains details of the project for improving the Joomla Media Manager.

- [Guidelines](Guidelines) - some notes on standards, plus procedure of setting up this Joomla project.

## Current
This is not a "new" Media Manager but rather a cleanup. Currently the clone contains the following:

- Plugin events: Also see the following repos:
    - https://github.com/yireo/plg_media_example
    - https://github.com/yireo/plg_media-editor_example
- Plugins
    - Image Cropper plugin (Elmar Plantenga, Sander Potjer)
    - Image Filters plugin (Dimitris Grammatikogiannis)
- Item views: Preview of PDF, image, video
- Improved navigation tree
- Preliminary support for FlySystem
- Database entries for media
- Drag & Drop behavior
- Create subfolders automatically ("folder1/folder2/folder3")

## Tasks
Identifiable tasks wil be extracted for the wiki into the milestone "Tasks / workbreakdown", and labeled "todo Generic"

## Pending (short term)

### General
- Go through all code and add fixes for @todo items, these are listed as issues in the tracker
- Make use of GitHub Projects (Marco, Jisse)

### Categories
To implement various other features (access, meta-data, FlySystem) it would be ideal to have a virtual layer for managing things. We have decided to use the existing category system - one way or the other. This will change fundamentals of the current modelling. Thanks to categories, the following can be added to folders: Owner, ACL, timestamps, sorting, counter.

The GUI for managing specific categories (Edit Category) will need to include filesystem-specific attributes.

- Create a new database field `parent_id`
- Create a new database field `category_id`
- Load category information when loading folder model. Create category otherwise.
- Create a menu with "Images" and "Categories"
- Add a task bar for batch processing (move, etc)
- Rename "Folders" to "Categories" within GUI text

*Involved: Marco Dings, Jisse Reitsma, Allon Moritz*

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

- Add an MD5 search when loading a file via `loadByPath`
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

*Involved: Jisse Reitsma, Marco Dings, Niels Nübel, Allon Moritz*

### JavaScript-based item views
The current draft of the item view shows a preview of the file at hand (for instance image previews, or a PDF viewer, or a `<video>` tag). Editing images is done via Media Editor Plugins. However, when editing a single image with multiple Media Editor Plugins, the file is stored to the filesystem every time again and again. Better would it be to refactor this into reusage of a `<canvas>`, which also brings in the possibility to daisy-chain Media Editor Plugins.

To implement this, plugins that are chainable will have a protected variable `$chainable` and will be moved to a subpanel on the right.

*Involved: Dimitris Grammatikogiannis, Elmar Plantenga*

### Image transformations
Images (and files) should be transformed using actions (rotate, thumbnail) that are chainable (returning the image or file to the next action in line), where
there is perhaps a workflow manager that allows on how these actions are chained (in what order, what happens when one action breaks the chain). Each action
should have an `execute($image)` method that returns the modified `$image`. There should be an interface `Joomla\MediaManager\Image\ActionInterface` (in
`libraries/vendor/joomla-projects`).

The actions should not be callable via an observer / observable pattern, but a Chain of Command - each action is able to execute its command on a file (via. Plugins are then called upon from within the Media Manager panes when uploading new images, but also when detecting already uploaded images via FTP or git (import).

New actions could also be added via Joomla plugins in the end. For instance, a new plugin could add 4 or 5 different actions in a subfolder `actions/`. 

- Plugin for creating thumbnails
- Plugin for rotating images
- Plugin for scaling images
- Plugin for cropping images
- (Plugin for adding watermarks)
- Plugin for creating multiple images for responsiveness

*Involved: Victor Vogel, Ufuk Avcu*

### Folder navigation
The original MVC structure of navigating through files has been revamped, replacing for instance IFRAMEs with AJAX calls. There are still some pending features to mark the functionality as stable:

- Search Tools (Filter images by type, name, size, etcetera)
- Allow for resizing the width of the left panel
- Only expand categories/folders to a certain depth. Allow to expand or collapse categories.

*Involved: Dimitris Grammatikogiannis, Jisse Reitsma, Roland Dalmulder, Niels Nübel*

### Drag & Drop
The category view of items should include an option to drag and drop new files to a specific category, from the users desktop to Joomla.

- Drag & Drop file upload (using HTML5 drag & drop)
- ^C, ^V File upload

*Involved: Marco Dings*

### Category page performance
The category page needs to be checked for performance: How will it behave under large amounts of images in the same folder? How will the thumbnails be generated? Also make this correlate with automatic file actions (like creating thumbnails at upload time, rotating actions via plugins).

- Test with large number of files
- Test with large filenames
- Test with large files
- Lazy loading of images

### Fix modal popup
The current work has broken the functionality of the modal popup to insert images into other components (like `com_content`). This needs to be fixed and possibly improved.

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

- Reuse categories (`com_xxx`) of Akeeba (?) - Please add documentation here!
- Test script for dummy images ([example gist by Jisse](https://gist.github.com/jissereitsma/115b62ecb7689b4e5dc7a9aa02fe3c7a))

*Involved: Christiaan Klatte, Peter Martin*

### Unit testing & integration testing
Unit tests should be created to allow for testing all of the features that are going to be built. Plus, it will allow for the current code to be refactored to allow for better testing, thus becoming better code.

*Involved: Yves Hoppes*

### Testing
Well, testing everything.

*Involved: Rene Kreijveld, Elisa Foltyn, Joris Stolker, Wilco Alsemgeest*

## Pending (long term)

### Frontend rendering
When there are multiple images bound together, because they are the same image in multiple formats, there should be a rendering mechanism (both in the WYSIWYG editor and in the frontend templating) to determine the right output.

*Involved: Marco Dings, Niels Nubeln*

### FlySystem
Implement support for FlySystem, to add support Dropbox, S3 / AWS, Google Drive. This requires a solid OOP approach of file handling. This will raise requirements to PHP 5.6.

- Implement current FlySystem interface permanently
- Create Media Storage Plugins for S3, Dropbox and others

*Involved: Marco Dings, Jisse Reitsma*

### Streaming files
Because files are virtual now (with FlySystem integration complete) the original files can be moved elsewhere (for instance outside of the document root). For this to work, all image requests to `/images/` need to be rewritten using Apache rewrite rules (using a file `/images/.htaccess`) to `/images/index.php`. This allows for ACLs to be properly implemented as well.

### Other ideas / issues
- Workflow manager to allow chaining actions on files (image resize, rotate, thumbnail, etc)
    - Possibly using a graphical interface for chaining plugin actions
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
