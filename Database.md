> # Notice
> This chapter needs to be reviewed by a project member as it doesn't contain accurate information anymore!

# Task: Database entries
For each item (`image`, `pdf` or whatever) in the filesystem, a database record is created. This works in the current state already to some extent, but some more things need to be fixed:

- Add an MD5 search when loading a file via `loadByPath`
- Virtual images: Output image using PHP streaming
- Additional fields for ACLs, parameters, Versioning, etc
- Cleaning up old records for deleted files (via a button)
- Upload new files via FTP and synchronize database (via a button)
- Creating database records / cleaning obsolete database records
  - When AJAX view is loaded, create database record per file on the fly
  - Button to create database records for all files (ala SmartSearch)
  - CLI tool to manually synchronize
  - Cronjob to manually synchronize
  - Possibly an inotify script
- Custom fields
- Add fields for `version`, `catid`, `hits`, `language` to `#__media_files`
- New table: `#__media_attributes` with `media_files_id`, `media_type`, `key`, `value` to store stuff like ALT tag, video height, label, etcetera instead of storing in `params` field (because in separate table the data can be searched faster).

### Categories
- Every folder should have corresponding category
- Navigation includes category filter (besides language filter, access filter, etcetera)

### Options for file location
- **Original folder location without images/index.php and images/.htaccess** (default): 
  - No support for htaccess needed
  - No performance loss
  - No ACL possible
- **Original or other folder location with images/index.php and images/.htaccess**:
  - Support for htaccess required
  - ACL possible
  - Possible performance loss
  - Location configurable
- **Hashed filenames**:
  - Support for htaccess required
  - Needed to guarantee anonymity of file names
  - Location configurable

### Conventions for filename standards while uploading:
- Language indication: `FILENAME_en-GB.jpg` / `FOLDER/en-GB/FILENAME.jpg`
- No language code means a language field `*` for the database record

### SFTP Upload for Hashed filenames
- Files are uploaded using SFTP to `/images` with option for subfolders (example: `images/products/honda.jpg`)
- Files are automatically moved to `/files` with hash based upon original location in `images/` (example: `files/cda9879878787878bb78b7b77b.jpg`) and a database record is created
- Images are served with an URL from `/images` (example: http://example.com/images/products/honda.jpg)
- Image is rewritten using an `.htaccess` rewrite (example: `images/index.php?file=products/honda.jpg`)
- PHP script outputs actual file (example: `files/cda9879878787878bb78b7b77b.jpg`