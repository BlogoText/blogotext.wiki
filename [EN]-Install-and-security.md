> **! ** This document is currently being written.
> **! ** This document is for BT> = 3.8

***

### Server Requirements
- Apache or Nginx server
- MySQL server or mariaDB or SQLite
- PHP version 5.5 or higher
- PHP extensions
    - PDO with pdo_sqlite or pdo_mysql
    - GD
    - cURL
    - mbstring
    - intl
    - GZip

### Security
- Linux server (debian ...) and kept up to date
- support for HTTP2 or HTTPS
- secure and up-to-date web server
    - dedicated user and limited to the web folder
    - chmod 755 on folders and 644 on files
- BlogoText updated
- Rename the admin folder of BlogoText
- Remove all references from BlogoText in your theme
