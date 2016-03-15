The DataFinder system consists of two clients one handling the tasks related to data management and one handling the administrative tasks (e.g. data modeling, configuration of storage resource, etc.). The minimum requirement concerning the server infrastructure is a WebDAV server which is conform to the WebDAV basic specification ([RFC4918](http://www.ietf.org/rfc/rfc4918.txt)) or a Subversion server. These server store configuration data, the logical data structure, and optionally the managed data files. 

More information on WebDAV and related tools can be obtained from the [WebDAV Resources](http://www.webdav.org/) web site.

## Supported Meta Data Servers

Actively tested and supported are the servers:
* WebDAV -- [Catacomb](http://catacomb.tigris.org/) (open source)
 * [[Configuration information|Catacomb]]
* WebDAV -- [Apache + mod_dav](http://httpd.apache.org/docs/2.0/mod/mod_dav.html) (open source)
 * [[Configuration information|Apache]]
* [Subversion](http://subversion.apache.org/) (open source)
 * Supported since Subversion 1.5. No special configuration required.
For real project scenarios the best choice is the Catacomb WebDAV server which implements additional
WebDAV specification (e.g. searching, access control) which in-turn are required for corresponding functionality of the !DataFinder clients. 

## Quick Start
* [[WebDAV XAMPP]]