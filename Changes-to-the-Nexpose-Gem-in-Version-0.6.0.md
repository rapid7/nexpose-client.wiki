Release 18 December 2013.

There are breaking changes in 0.6.0. Underlying calls to Nexpose have changed, and some calls may not work against versions older than 5.8.2 of Nexpose. This applies to methods which relied on the clean_data_table! method, as well as to the list_scan_templates method.

The majority of version 0.6.0 is backwards compatible with 0.5.0

## Bug Fixes

Engines could not be saved through the gem if they included reserved XML entity characters.

## New Features

Adds _users_ array to _Site_ object, which allows them to be retrieved and saved. Prior to 0.6, the access list to a site could be eliminated by saving through the API.

The asset_vulns call now uses the proper string identifier as the ID. For the console-specific ID, users can still call _console_id_. The return value also includes date information for verified vulns.

Report calls have been modified to accommodate SQL statements.

Report Filter classes now have build in equality methods.

Connection#scan_templates method now returns a list of summary objects with id and name. It was previously just a list of the IDs.