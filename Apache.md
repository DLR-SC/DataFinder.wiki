## Notes on usage of Apache + mod_dav
Current versions of the Apache web server can be obtained from the [Apache Download](http://httpd.apache.org/download.cgi) web site. It is recommended to use the Apache version 2. The installation notes can be found [here](http://httpd.apache.org/docs/2.2/). Please note that the search functionality of the !DataFinder User Client is not available as the mod_dav module does not support the DASL WebDAV extension.

The minimum installation process on Linux systems using the Apache version 2.2.15 would look as follows:
```
tar -xvzf httpd-2.2.15
cd httpd-2.2.15
./configure --enable-so
            --enable-dav
            --enable-dav-fs
            --prefix=<PATH_TO_APACHE_INSTALL_DIR>

make
make install
```
Then the configuration file `httpd.conf` which is located in directory `<PATH_TO_APACHE_INSTALL_DIR>/conf` has to be adapted as follows:
```
# This location should be writable by user and group of the Apache process
DAVLockDB <PATH_TO_APACHE_INSTALL_DIR>/var/DAVLockDB

# This enables WebDAV on location "webdav"
<Location /webdav>
    DAV on
</Location>

# This is required so mod_dav is not confused by missing trailing slashes of URLs
BrowserMatch "^" redirect-carefully
```
Aftwards start the web server and the WebDAV location should be accessible using URL http://localhost/webdav.
```
<PATH_TO_APACHE_INSTALL_DIR>/bin/apachectl start
```
