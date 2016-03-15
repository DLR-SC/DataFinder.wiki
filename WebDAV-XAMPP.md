When trying to play around with DataFinder the easiest way to obtain a WebDAV server is to use a pre configured Apache package, e.g. the XAMPP. XAMPP is available for different operating system, particularly versions for Windows and Linux are available. For more information see the [XAMPP web site](http://www.apachefriends.org/en/xampp.html).

The following steps show basic installation and required adaptations of the WebDAV configuration so it is usable with !DataFinder. The installation description is based on XAMPP version 1.7.3. Detailed information can be obtained from the [XAMPP web site](http://www.apachefriends.org/en/xampp-windows.html#522).

1. Download the [installer](http://www.apachefriends.org/download.php?xampp-win32-1.7.3.exe).
2. Execute the downloaded installer, choose your installation directory and start the install process.
    ![](https://wiki.sistec.dlr.de/DataFinderOpenSource/EstablishInfrastructure?action=AttachFile&do=get&target=installer.PNG)
3. Configure your installation by using the opened command shell and use the proposed default values.
    ![](https://wiki.sistec.dlr.de/DataFinderOpenSource/EstablishInfrastructure?action=AttachFile&do=get&target=configuration.PNG)
4. Adapt the WebDAV configuration file `httpd-dav.conf` which is located in directory `<XAMPP_INSTALLATION_HOME>\apache\conf\extra` as follows. You can also download the [adapted file](https://wiki.sistec.dlr.de/DataFinderOpenSource/EstablishInfrastructure?action=AttachFile&do=view&target=httpd-dav.conf) (used installation root directory `C:`).
```
...
<Directory "C:/xampp/webdav">
...
# Comment out the following 3 lines to allow writing access to every user
#    <LimitExcept GET OPTIONS>
#        require valid-user
#    </LimitExcept>
</Directory>
...
BrowserMatch "^Dreamweaver-WebDAV-SCM1" redirect-carefully
BrowserMatch "MSIE" AuthDigestEnableQueryStringHack=On
# Add the following line so Apache is not confused by missing trailing slashes
BrowserMatch "^" redirect-carefully
...
```
5. Start the Apache server using the XAMPP Control Panel Application ![](https://wiki.sistec.dlr.de/DataFinderOpenSource/EstablishInfrastructure?action=AttachFile&do=get&target=xampp_shortcut.PNG).
![](https://wiki.sistec.dlr.de/DataFinderOpenSource/EstablishInfrastructure?action=AttachFile&do=get&target=apache_start.PNG)
6. The WebDAV server is now accessible using the URL http://localhost/webdav/. Files stored via WebDAV are put below the directory `<XAMPP_INSTALLATION_HOME>\webdav`.
![](https://wiki.sistec.dlr.de/DataFinderOpenSource/EstablishInfrastructure?action=AttachFile&do=get&target=testpage.PNG)

**Congratulations you have successfully installed the WebDAV server!!**
