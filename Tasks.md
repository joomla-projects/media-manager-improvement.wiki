> # Notice
> This tasks will be transformed into issues on some point!

# Tasks

## Short term tasks
The following tasks have been moved from the main page to here, to identify these tasks as still important but depending on the tasks on the main page. We can't start with these tasks until the main tasks have taken shape.

### Testing script for subcategories
A PHP script (CLI) would need to be created to generate dummy `com_media` subcategories (with or without corresponding folders) containing dummy images. This script will then be used for benchmarking the Media Manager under heavier loads - both for performance and usability.

- Reuse categories (`com_xxx`) of Akeeba (?) - Please add documentation here!
- Test script for dummy images ([example gist by Jisse](https://gist.github.com/jissereitsma/115b62ecb7689b4e5dc7a9aa02fe3c7a))

*Involved: Christiaan Klatte, Peter Martin*

### Search page
A search page where the user can search for images throughout the full system.

- Add a search page
- Add filters for the search

*Involved: Roland Dalmulder*

### Fix modal popup
The current work has broken the functionality of the modal popup to insert images into other components (like `com_content`). This needs to be fixed and possibly improved.

- Add ACL support to limit uploads per media type (example: `svg`)

*Involved: Jisse Reitsma, Christiaan Klatte*

### Webdesign cleanup
Numerous HTML elements have gotten `style` attributes during the process of refactoring. All styling needs to be moved to CSS (and LESS?), all `style` attributes should be removed from HTML and in general, better styling needs to be applied.

*Involved: Christiaan Klatte*

### Category page performance
The category page needs to be checked for performance: How will it behave under large amounts of images in the same folder? How will the thumbnails be generated? Also make this correlate with automatic file actions (like creating thumbnails at upload time, rotating actions via plugins).

- Test with large number of files
- Test with large filenames
- Test with large files
- Lazy loading of images

### Enhance upload features
When uploading new files, there should be a plugin event `onMediaUpload` that then could be used for various tasks. By default, there would be a task that allows the current file to be stored under a new filename (using incremental aliases, in other words `myfile.png` and `myfile-1.png`). The original `JForm` XML field definition - used to upload the file - also is able to contain its own XML attributes (for instance `filters`) which is then forwarded as an additional parameter to the plugins. This will allow automatic filters to be applied to new uploads.

- Incremental file aliasing
- Media Manager upload events
- JForm XML instructions

*Involved: Dimitris Grammatikogiannis*

### Drag & Drop
The category view of items should include an option to drag and drop new files to a specific category, from the users desktop to Joomla.

- Drag & Drop file upload (using HTML5 drag & drop)
- ^C, ^V File upload

*Involved: Marco Dings*

### Testing
Well, testing everything.

*Involved: Rene Kreijveld, Elisa Foltyn, Joris Stolker, Wilco Alsemgeest*

### Cleanup
Go through all code and add fixes for `@todo` items, these are listed as issues in the tracker

## Possible other tasks

### Frontend rendering
When there are multiple images bound together, because they are the same image in multiple formats, there should be a rendering mechanism (both in the WYSIWYG editor and in the frontend templating) to determine the right output.

### FlySystem
Implement support for FlySystem, to add support Dropbox, S3 / AWS, Google Drive. This requires a solid OOP approach of file handling. This will raise requirements to PHP 5.6.

- Implement current FlySystem interface permanently
- Create Media Storage Plugins for S3, Dropbox and others

### Streaming files
Because files are virtual now (with FlySystem integration complete) the original files can be moved elsewhere (for instance outside of the document root). For this to work, all image requests to `/images/` need to be rewritten using Apache rewrite rules (using a file `/images/.htaccess`) to `/images/index.php`. This allows for ACLs to be properly implemented as well.