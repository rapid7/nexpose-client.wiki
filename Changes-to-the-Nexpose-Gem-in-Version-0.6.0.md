Release TBD.

There are breaking changes in 0.6.0. Underlying calls to Nexpose have changed, and some calls may not work against versions older than 5.8 of Nexpose.

The majority of version 0.6.0 is backwards compatible with 0.5.0

## New Features

Adds _users_ array to _Site_ object, which allows them to be retrieved and saved. Prior to 0.6, the access list to a site could be eliminated by saving through the API.

The _asset_vulns_ call now uses the proper string identifier as the ID. For the console-specific ID, users can still call _console_id_