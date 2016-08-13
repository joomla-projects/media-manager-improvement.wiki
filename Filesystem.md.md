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