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
- [Categories](Categories) (Allon Moritz)
- [Database](Database) (Jisse Reitsma)
- [Image Transformations](Image_Transformations) (Victor Vogel)
- [Unit Testing](Unit_Testing) (Yves Hoppes)

## Tasks
Identifiable tasks wil be extracted for the wiki into the milestone "Tasks / workbreakdown", and labeled "todo Generic".

### General
- Make use of GitHub Projects (Marco, Jisse)
- Divide tasks among volunteers

### [Categories](Categories)
*Involved: Marco Dings, Jisse Reitsma, Allon Moritz*

### [Media Types](Media_Types)
`Involved: Marco Dings, Jisse Reitsma`

### [Database](Database)
*Involved: Jisse Reitsma, Niels Nübel, Marco Dings, Peter Martin*

### [FlySystem](FlySystem)
*Involved: Jisse Reitsma, Marco Dings, Niels Nübel, Allon Moritz*

### [Item View](Item_View)
*Involved: Dimitris Grammatikogiannis, Elmar Plantenga*

### [Image Transformations](Image_Transformations)
*Involved: Jisse Reitsma, Victor Vogel, Ufuk Avcu*

### [Unit Testing](Unit_Testing)
*Involved: Yves Hoppes*

### Other tasks
All other tasks, not mentioned here are moved to [Long Term Tasks](Long_Term_Tasks.md).

## Preview
You can checkout this project by using this repo to checkout your sources directly. Alternatively, you can also use the site I have setup. Mail jisse@yireo.com for backend access:
http://joomlamediamanager.yireo-dev.com/administrator/

## Other details
Other details, like a history, are moved to [Others][Others.md].