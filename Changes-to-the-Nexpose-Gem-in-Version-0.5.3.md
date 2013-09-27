Release 27 September 2013.

There are no expected breaking changes in 0.5.3. The _NexposeAPI_ module has been removed, but all functionality remains in the Connection object. This should improve documentation.

Version 0.5.3 is backwards compatible with 0.5.0

## Bug Fixes

None.

## New Features

Adds _list_vuln_categories_ and _list_vuln_types_ methods, to aid in Scan Template manipulation.

Adds _find_vulns_by_date_ to search for vulnerability checks based upon when they were available in Nexpose.

Allow for creating, editing, and updating Scan Templates. Not all UI functionality is available, but new methods focus on enabling and disabling vulnerability and scanning features. Vulnerability, policy, and web spidering checks can be toggled. Vulnerability correlation, potential and unsafe checks can be toggled. Vulnerability checks can be enabled, disabled, or removed either individually, or by category or type.