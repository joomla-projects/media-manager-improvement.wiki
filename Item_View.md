> # Notice
> This chapter needs to be reviewed by a project member as it doesn't contain accurate information anymore!

# Task: Item View
The current draft of the item view shows a preview of the file at hand (for instance image previews, or a PDF viewer, or a `<video>` tag). Editing images is done via Media Editor Plugins. However, when editing a single image with multiple Media Editor Plugins, the file is stored to the filesystem every time again and again. Better would it be to refactor this into reusage of a `<canvas>`, which also brings in the possibility to daisy-chain Media Editor Plugins.

To implement this, plugins that are chainable will have a protected variable `$chainable` and will be moved to a subpanel on the right.