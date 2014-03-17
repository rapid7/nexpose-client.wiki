Release TBD

There are breaking changes in this release. When you update your Nexpose deployment to version 5.9, you will need to use at least version 0.7 of this gem in order to save asset groups. Multi-tenant calls are also redesigned and not backward compatible with earlier versions of the gem.

## Bug Fixes

TBD

## New Features

Adds support for Tagging, with a **Tag** class as well an numerous methods on the **Connection** class for querying tags and tagged elements.Modifies sites and groups to include tag information. Adds constants for searching by tags.

Adds the **Silo** class, allowing for creating, editing, and deleting silos.

Adds the **SiloProfile** class, allowing for creating, editing, and deleting silo profiles.

Adds the **MultiTenantUser** class, allowing for creating, editing, and deleting multi-tenant users.

Adds the **DiscoveryConnection** class, allowing for creating, querying, and deleting discovery connections. Changes to the **Site** class in coordination with this allows for adding and modifying dynamic sites.

Adds a 'dynamic' attribute to the **AssetGroupSummary** object, so that listing the asset groups will indicate whether a group is static or dynamic.

Adds a delete_scan method to the **Connection** object. This can be used to delete individual scans from the scan history of a site. Care should be exercised, as this is a backdoor into removing data which may require DBCC to be run afterward.