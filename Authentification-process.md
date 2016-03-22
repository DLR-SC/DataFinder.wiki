After accessing the DataFinder server, it might be needed, to access other systems (e.g other servers), that require different authentification. The authentification information should not be stored with the datafinder configuration, therefore a new approach needs to be developed and different authentication mechanisms provided.
## Requirements
 * Different ways to authenticate:
  * user password
  * Authentication using Grid certificates:
    * user's Grid (proxy) certificates (X.509)
    * [MyProxy](http://grid.ncsa.illinois.edu/myproxy/)
    * [SLCS](http://www.switch.ch/grid/slcs/about/) (Short Lived Credential Service) through Shibboleth
  * using public key infrastructure(see above)
  * none
 * Edit authentication information (preferences page)
 * Make a default for certificate based authentication or ldap authentication (???)
 * saving authentication information - or links to a certificate
    * keyCzar as key store implementation (link see below)
 
 * making certificate information available for signing content or for encrypting it

## Open Questions:
 * Generally Shibbolise !DataFinder?
  * [Why Shibboleth?](http://shibboleth.internet2.edu/why-shibboleth.html)
  * meaning to have one single sign on?! or actually using shibboleth? 
   * using Shibboleth is task of the it Manager in an organizatinonal structure (can not imagine how to fit it into the datafinder)

## Design ideas outline

### General
 * on datafinder server side:
  * configure authentication mechanisms (what store needs what kind of authentication in order to work properly --> not providing a password but the initial information)
 * try to figure out, what the server wants and needs and then provide the right interface for it
 * in user client: catch the authentication request
 * Possibility to point to a certificate in wizard, the certificate needs to be checked

### User Interface
 * three places for authentication:
   * preferences page/wizard:  list with all saved authentication mechanisms and passwords (?)
   * connection wizard to connect to datafinder configuration
   * connection wizard to connect to storage server via different authentication mechanisms (see above)
#### Approaches

**authentification-connect-dialog:**

![](https://raw.githubusercontent.com/DLR-SC/wiki-attachments/master/DataFinder/images/connect.PNG)

When clicking on preferences the ldap information window opens. When clicking on Edit the "authentification-edit-wizard" opens.

**authentification-edit-dialog:**

![](https://raw.githubusercontent.com/DLR-SC/wiki-attachments/master/DataFinder/images/authentification_edit_wizard.PNG)

**authentification-preference-wizard:**

![](https://raw.githubusercontent.com/DLR-SC/wiki-attachments/master/DataFinder/images/authentification_preferences_wizard.PNG)

When clicking on edit, the authentification-edit-wizard opens


### Internals
 * using a keystore to store passwords, certificates (also grid/proxy certificates) --> e.g. keyczar
   * does the work of keeping it save and helps encrypting things
 
## Solution

### affected classes


 * src.datafinder.persistence.privileges.privilegestorer ( 
Defines interface and default implementation for privilege-/ACL-related actions.) 


### Some links
crypptography modules for python:
 * [Cryptography and Python - workshop paper](http://www.python.org/workshops/1995-05/pct.html)
 * [PyCrypto Toolktit -- python library](http://www.dlitz.net/software/pycrypto/)
 * [cryptopy -- python library](http://pypi.python.org/pypi/cryptopy/1.O)
 * [keyCzar](http://www.keyczar.org/) -- open source cryptographic toolkit, initiated by the Google Security Team
 * [M2Crypto](http://sandbox.rulemaker.net/ngps/m2/) -- OpenSSL wrapper for Python, crypto toolkit for Python, using SWIG to tie to native libraries
 * [pyGlobus](http://acs.lbl.gov/projects/gtg/projects/pyGlobus/) -- binding of GT to Python using SWIG (can also create proxy certificates, like [](http://dev.globus.org/wiki/Security/ProxyCertTypes#Using_Python_to_Generate_a_Proxy_Certificate|here))
 * [pyGridWare](http://dev.globus.org/wiki/Python_Core) -- more Python Globus goodness

## Dependent Feature
Cloud Integration: [Launchpad](https://blueprints.launchpad.net/datafinder/+spec/amazon-s3-support)

