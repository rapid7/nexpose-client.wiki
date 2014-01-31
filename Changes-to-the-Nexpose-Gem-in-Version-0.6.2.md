Release 31 January 2014

There are no breaking changes in this release.

## Bug Fixes

Adds missing constants for Asset Filter Searching around last scan date: BETWEEN and EARLIER_THAN.

Fixes ScanTemplate#copy method. It should now correctly assign the "new" template ID and alter the name of the copied template, so that the new template can be saved to the console.

AssetGroup#rescan_assets method now calls correct ad hoc scan method, returning a list of successful scans.

ReportConfig#build method now generates a report immediately if the generate_now flag is supplied.