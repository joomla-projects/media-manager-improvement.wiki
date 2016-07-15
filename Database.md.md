For each item (`image`, `pdf` or whatever) in the filesystem, a database record is created.

- Button to create database records for all files

- Virtual images: Output image using PHP streaming
- Additional fields for ACLs, parameters, multilingual, versioning, etc
- Cleaning up old records for deleted files (via a button)
- Upload new files via FTP

### FTP Upload
- Files are uploaded using FTP to `/images` with option for subfolders (example: `images/products/honda.jpg`)
- Files are automatically moved to `/files` with hash based upon original location in `images/` (example: `files/cda9879878787878bb78b7b77b.jpg`)
- Images are served with an URL from `/images` (example: http://example.com/images/products/honda.jpg)
- Image is rewritten using an `.htaccess` rewrite (example: `images/index.php?file=products/honda.jpg`)
- PHP script outputs actual file (example: `files/cda9879878787878bb78b7b77b.jpg`)

### Multilingual