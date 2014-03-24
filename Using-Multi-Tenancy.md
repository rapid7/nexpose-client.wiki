Here's a walk-through of how to use a Multi-Tenancy, as of version 0.7.0 of the gem.

## The Basics
There are three objects you will use when working with Multi-Tenancy.
* SiloProfile - Defines the features available to a silo and can be used limit the features available to each silo.
* Silo - Can be used to define your tenant and their asset and user limitations.
* MultiTenantUser - Is similar to user but can also define access and permissions across different silos.

The Connection has methods for getting a summary for each object:`nsc.list_silo_profiles` `nsc.list_silos` `nsc.list_silo_users`

There are also methods in the Connection to delete each object:`delete_silo_profile(id)` `delete_silo_user(id)` `delete_silo(id)`

The following methods are shared across each object: `load(nsc, id)` `save(nsc)` `delete(nsc)`

The `copy(nsc, id)` method is shared between Silo and SiloProfile.

profile = SiloProfile.load(nsc, 'pci_profile')
profile.restricted_report_formats << 'text'
profile.save(nsc)