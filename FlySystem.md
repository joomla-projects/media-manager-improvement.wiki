# Task: Flysystem
Add preliminary Flysystem support: Currently the new setup includes "preliminary support" for FlySystem, meaning that there is an interface `MediaModelFileAdapterInterfaceFlysystem` that is kept in sync with the FlySystem adapter `AdapterInterface` and which is used by the `com_media` component.

Other actions on images also need to be integrated, for instance image manipulation using libraries like Imagine. The current `File` model would need to have a proxy to make the right callbacks into the right library.

- Reuse new Filesystem package https://github.com/joomla-framework/filesystem
- A brainstorm on the consequences of FlySystem on the current table layout

Also see [Long Term Task](Long_Term_Tasks.md).