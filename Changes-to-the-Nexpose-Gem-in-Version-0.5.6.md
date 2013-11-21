Release 21 November 2013.

There are no breaking changes in 0.5.6

Version 0.5.6 is backwards compatible with 0.5.0

## New Features

Adds _timeout_ argument for scan initiation. A request to initiate a scan could timeout if it took more than 60 seconds to get a response from Nexpose (typically because of heavy load). When this happens, the gem would initiate a new scan request, which will fail with a cryptic message indicating that a scan is already running.