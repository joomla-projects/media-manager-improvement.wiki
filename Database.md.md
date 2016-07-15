For each item (image, pdf or whatever) in the filesystem, a database record is created. This works, but some more things need to be fixed:

- Virtual images: Output image using PHP streaming
- Additional fields for ACLs, parameters, Versioning, etc
- Cleaning up old records for deleted files (via a button)
- Upload new files via FTP and synchronize database (via a button)