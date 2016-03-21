This page explains the basics of the DataFinder release management.

## Release Number Format
 * The release number format is: 
 ```
major.minor.bugfix
```    
   Examples: 2.0.0, 2.1.0, 2.2.1    
   Increase the **major** part if you made "big" changes or changes that cause non-trivial updates, e.g. completely new GUI, changes of the storage format, incompatible script API.    
   Increase the **minor** part for regular feature releases.    
   Increase the **bugfix** part for releases which resolve a number of bugs.

## Release Planning
At least all major and minor releases should be planned. For release planning Lauchpad is used. All changes are made to the trunk series which is registered with Launchpad. An overview of all currently planned milestones and existing releases gives: https://launchpad.net/datafinder/trunk

If you want to add a new release, you should perform the following steps:
 * [Add a new milestone](https://launchpad.net/datafinder/trunk/+addmilestone) and specifiy at least **a name, the expected release date, and a short description**.
 * Use the following name template:
 ```
 DataFinder RELEASE_NUMBER
 ```
 * Connect the required bugs / blueprints to the milestone.

## Release Creation
 * **Prerequisites:**
  * All bugs and blueprints of the specific milestone are fixed / implemented.
  * Documentation is updated:
    * Update the files [CHANGES.txt](https://github.com/DLR-SC/DataFinder/blob/master/CHANGES.txt), [README.txt](https://github.com/DLR-SC/DataFinder/blob/master/README.txt), and [AUTHORS.txt](https://github.com/DLR-SC/DataFinder/blob/master/AUTHORS.txt]].
    * Update all required Wiki resources.
  * All tests are successfully performed using the latest SNAPSHOT release:
   * Perform tests for all supported operating systems (see [[operating systems for which a build job exists|Continuous Integration]]).
   * Use the test script for every meta data / data store.
   * Manually check the basic functionalities following this [Testmatrix.pdf](https://github.com/DLR-SC/wiki-attachments/tree/master/DataFinder/files/Testmatrix.pdf).


 * **Release creation:**
  * Connect to our [Continuous Integration system](https://ci.sistec.dlr.de/hudson/view/DataFinder/) (DLR-Intranet only). Perform a release build for every supported operating system.
   * Make sure your are logged in and have sufficient privileges.
   * Create a release for every Nightly Build using the release button.
    * Release options:
     * RELEASE_VERSION: Specfiy the release number, e.g. 2.2.0
     * GENERATE_RELEASE_VERSIONS: For Windows XP you can attach the generated NSIS installers a configuration URI. Just add a new name URI pair for an additional release.
     [Create Release View in Jenkins](https://github.com/DLR-SC/wiki-attachments/tree/master/DataFinder/images/release_build.PNG)
  * Create the release tag:
  ```
  bzr tag <TAG_NAME> --directory=lp:datafinder --revision=<REVISION>
  ```    
    For **<TAG_NAME>** use the release number (e.g., 2.2.0). For **<REVISION>** use the bazaar revision on which the release build is based (e.g., 220). 

 * **Reworking:**
  * Set the **version** property in the file [setup.cfg](https://github.com/DLR-SC/DataFinder/blob/master/setup.cfg) to the next release number.
  * Change the status of all bugs to **Fix Released**.
  * Release the corresponding milestone on [Launchpad](https://launchpad.net/datafinder/trunk).
   * Attach the default release files to the milestone and rename them as required:
    * Clients: `DataFinder-<X.Y.Z>-RELEASE-<REVISION>_User+Admin.<[exe|.tar.gz]>`
    * Source: `DataFinder-<X.Y.Z>-RELEASE-<REVISION>.<[zip|.tar.gz]>`
    * Scripting API: `DataFinder-Scripting-API-<X.Y.Z>-RELEASE-<REVISION>.<[zip|.tar.gz]>`
   * Upload these files to [SourceForge](https://sourceforge.net/projects/datafinder/files/).
  * Add a news entry on Launchpad.
