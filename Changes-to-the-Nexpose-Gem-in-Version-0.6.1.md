Release 9 January 2014

There are no breaking changes in this release.

## Bug Fixes

The _Connection#filter_ method was not correctly converting asset IDs following the 5.8.2 release.

The _Connection#download_ method did not have the binary flag on, so files written to disk could have binary difference from the version pulled from Nexpose.