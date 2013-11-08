Release 8 November 2013.

There are no breaking changes in 0.5.5

Version 0.5.5 is backwards compatible with 0.5.0

## Bug Fixes

Several calls to the Security Console did not protect against XML entities ("<&>'). Calls using these characters would fail because of invalid XML. The calls are now sent as valid XML.

## New Features

Exposes database maintenance tasks through the _Connection#db_maintenance_ command.

Adds _timeout_ argument for ad hoc report generation. Ad hoc reports would timeout if they took more than 60 seconds to generate. When this happens, the gem would initiate a new ad hoc report. Timeout defaults to 5 minutes, but can be manual set longer when it is know that a report will take much longer.