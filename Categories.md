> # Notice
> This chapter needs to be reviewed by a project member as it doesn't contain accurate information anymore!

# Task: Categories
To implement various other features (access, meta-data, FlySystem) it would be ideal to have a virtual layer for managing things. We have decided to use the existing category system - one way or the other. This will change fundamentals of the current modelling. Thanks to categories, the following can be added to folders: Owner, ACL, timestamps, sorting, counter.

The GUI for managing specific categories (Edit Category) will need to include filesystem-specific attributes.

- Create a new database field `parent_id`
- Create a new database field `category_id`
- Load category information when loading folder model. Create category otherwise.
- Create a menu with "Images" and "Categories"
- Add a task bar for batch processing (move, etc)
- Rename "Folders" to "Categories" within GUI text

### Folder navigation
The original MVC structure of navigating through files has been revamped, replacing for instance IFRAMEs with AJAX calls. There are still some pending features to mark the functionality as stable:

- Search Tools (Filter images by type, name, size, etcetera)
- Allow for resizing the width of the left panel
- Only expand categories/folders to a certain depth. Allow to expand or collapse categories.
