> # Notice
> This chapter needs to be reviewed by a project member as it doesn't contain accurate information anymore!

# Task: Flysystem
Add preliminary Flysystem support: Currently the new setup includes "preliminary support" for FlySystem, meaning that there is an interface `MediaModelFileAdapterInterfaceFlysystem` that is kept in sync with the FlySystem adapter `AdapterInterface` and which is used by the `com_media` component.

Other actions on images also need to be integrated, for instance image manipulation using libraries like Imagine. The current `File` model would need to have a proxy to make the right callbacks into the right library.

- Reuse new Filesystem package https://github.com/joomla-framework/filesystem
- A brainstorm on the consequences of FlySystem on the current table layout

Also see [Long Term Task](Long_Term_Tasks.md).

## Dealing with the filesystem syncing
There are two options to approach the issues of a folder hierarchy while keeping an eye on future integration with FlySystem. Here are these two approaches and the pros and cons:

## Local Filesystem First
- Pros
    - Still editable via FTP, SSH and git
    - Low barrier for major part of end-users
- Cons
    - Local filesystem not needed for S3

## Virtual Hierarchy First ("categories"?)
- Pros
    - Additional features are already done in com_categories
        - Tags
        - ACLs
        - Multilinguality
        - Sorting
        - Counter of sub-entities ("files")
- Cons
    + Todo