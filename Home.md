## TL&DR

Create an mediamanager for that lives up to today’s users expectations in handling images for websites. The mediamanager should be extensible as for workflow, actions/transformation on media and also for supported mediatypes

This wiki contains details of the project for improving the Joomla Media Manager.

- [Guidelines](Guidelines) - some notes on standards, plus procedure of setting up this Joomla project.

## Current status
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
- Create subfolders automatically (`folder1/folder2/folder3`)

## Codesprint Vienna
During a codesprint in Vienna on November 29th to December 1st, the following tasks (see below for a description) will be picked up:

- General (Marco Dings, Jisse Reitsma)
- Categories (Allon Moritz)
- Database (Jisse Reitsma)
- Image Transformations (Victor Vogel)
- Unit testing and integration testing (Yves Hoppes)

## Tasks
Identifiable tasks wil be extracted for the wiki into the milestone "Tasks / workbreakdown", and labeled "todo Generic".

### General
- Make use of GitHub Projects (Marco, Jisse)
- Divide tasks among volunteers

### [Categories](Categories.md)

*Involved: Marco Dings, Jisse Reitsma, Allon Moritz*

### Media Type
See [Media Types](Media_Types.md).

*Involved: Marco Dings, Jisse Reitsma*

### Database
See [Database](Database.md).

*Involved: Jisse Reitsma, Niels Nübel, Marco Dings, Peter Martin*

### Flysystem
See [FlySystem](FlySystem.md).

*Involved: Jisse Reitsma, Marco Dings, Niels Nübel, Allon Moritz*

### Item view
See [Item View](Item_View.md).

*Involved: Dimitris Grammatikogiannis, Elmar Plantenga*

### Image transformations
See [Image Transformations](Image_Transformations).

*Involved: Jisse Reitsma, Victor Vogel, Ufuk Avcu*

### Search page
A search page where the user can search for images throughout the full system.

- Add a search page
- Add filters for the search

*Involved: Roland Dalmulder*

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

### Other tasks
All other tasks, not mentioned here are moved to [Long Term Tasks](Long_Term_Tasks.md).

## Preview
You can checkout this project by using this repo to checkout your sources directly. Alternatively, you can also use the site I have setup. Mail jisse@yireo.com for backend access:
http://joomlamediamanager.yireo-dev.com/administrator/

## Other details
Other details, like a history, are moved to [Others][Others.md].