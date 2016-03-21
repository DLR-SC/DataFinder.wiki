The continuous integration builds are established using Hudson and are accessible [here](https://ci.sistec.dlr.de/hudson/view/DataFinder).
Notfications on failed builds are sent to [datafinder-dev mail list](http://www.sistec.dlr.de/mailman/listinfo/datafinder-dev).

The following builds are available:

On a Win32 box we have:

 * DataFinder_Commit_Build_WinXP_32Bit
 * DataFinder_Nightly_Build_Win32
 * DataFinder_Documentation_Build

On a Suse Linux Enterprise Edition 10 box we have:
 * DataFinder_Commit_Build_SLED10_64Bit
 * DataFinder_Nightly_Build_SLED10_64Bit
 
Name |Description |Build Targets
-----|------------|-------------
DataFinder_Commit_Build_WinXP_32Bit |This job checks every 15 minutes the bazaar repository. If there are any changes it will start a build and runs all unit tests. | test 
DataFinder_Nightly_Build_Win32 |This job is the nightly build of the project and is executed every night at 22:00. This build additionally creates coverage and pylint reports as well as snapshots of the source and binary distribution. |test, audit, sdist, bdist 
DataFinder_Documentation_Build |After the DataFinder_Nightly_Build_WinXP_32Bit is finished this jobs generates the Epydoc developer documentation. |doc 
DataFinder_Nightly_Build_SLED10_64Bit | Nightly build on SLED10 which creates snapshots of the source and binary distribution. |test, sdist, bdist 
DataFinder_Commit_Build_SLED10_64Bit |Commit build on SLED10. | test 
