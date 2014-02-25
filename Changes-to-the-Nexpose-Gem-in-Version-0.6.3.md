Release 25 February 2014

There are no breaking changes in this release. This release converts to using an #as_xml method to return REXML objects, but the old #to_xml_elem methods are aliased for backwards compatibility.

## Bug Fixes

Addresses comments not saving correctly when saving Vulnerability Exceptions.

Properly sanitize the description and alerts when saving a Site.