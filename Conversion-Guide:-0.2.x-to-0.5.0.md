This is a break-down of the breaking API changes between versions 0.2.x and 0.5. It should aid in converting existing scripts which you may have written. I've tried to organize these by which ones are most likely to affect existing code. This document does not extensively cover wholly new features introduced in the 0.5 version of the gem.

## Site

_site_listing_ has been renamed to _list_sites_, or simply _sites_. The _SiteListing_ class has been removed in lieu of this method.

Similarly, _site_device_listing_ has been renamed to _list_site_devices_, or simply _devices_.

_site_delete_ has been renamed to _delete_site_.

Sites no longer store the underlying IPs in the _IPRange_ class as _IPAddr_ objects. They are simply strings, which make for easier comparison with external resources. It still uses the _IPAddr_ class in places for validation.

The _Site.scan_ method now returns a _Scan_ object. See the **Scan** section below.

## Asset Group

_asset_group_delete_ has been renamed to _delete_asset_group_.

The _rescan_assets_ methods returns a Hash with site IDs as the key, providing more information and context than the call used to.

## Scan

The _site_device_scan_start_ method has been removed. It is replaced by several different methods meeting the different purposes this single method was trying to achieve. The new methods are: _scan_device_ and _scan_devices_ (to scan by Device, an object returned by other methods in the gem), _scan_asset_ and _scan_assets_ (to scan by host name or IP address), _scan_ips_ (to scan by raw IP addresses), and _scan_site_ (to scan an entire site).

_scan_pause_ and _scan_resume_ has been renamed to _pause_scan_ and _resume_scan_.

_scan_site_ now returns a new object, _Scan_. It contains the scan and engine IDs. Previously, the method returned an Array of this information.

## Report

_report_listing_ has been renamed to _list_reports_, or simply _reports_.

The method _get_report_config_ has been removed in favor of _ReportConfig.load_.

## Report Template

The method _report_template_listing_ is now _list_report_templates_, or simply _report_templates_.

The method _get_report_template_ has been removed in favor of _ReportTemplate.load_.

## Engine

The _EngineConfig_ class has been renamed to simply _Engine_.

The initializer for _Engine_ has changed. Instead of passing a _Connection_ object, you pass the _address_, and optionally _name_ and _port_.

    engine = Engine.new('10.2.0.10', 'Miami Engine', 40814)

Introduced _load_ method for pulling existing engine configuration.

    engine = Engine.load(nsc, 5)

The _save_ method has to be handed a _Connection_ object.

## EnginePool

Call either the _list_engine_pools_ or _engine_pools_ method to get a list of engine pools. Used to be a method on _EnginePool_.

The _EnginePool_ constructor arguments have be reordered to better map to the most common use case.

    pool = EnginePool.new('East Coast Pool', 'silo')

_EnginePool_ methods have been reorganized to match interface elsewhere. The following methods were removed: _load_details_, _update_, _create_. The corresponding methods are now _load_ and _save_. The _save_ method handles whether it is an update or created based upon whether the _id_ is set to -1.

## Credential

The _AdminCredentials_ class has been renamed to _Credential_ (not plural, as it represents a single credential).

The field _securityblob_ has been shorted to _blob_.

There is no longer a need for the _isblob_ field, and it was removed.

The _set_credentials_ method has been removed (duplicated functionality of another method).

Several _set_ methods were removed. They can be accessed directly, such as _cred.host = 'xyz'_.

Method _set_privilege_credentials_ renamed to _add_privilege_credentials_.

# Vulnerability

_vuln_listing_ has been renamed to _list_vulns_, or simply _vulns_.

## Alert

The _Alert_ field _alert_ changes to _type_.

## Ticket

Ticketing has been completely rewritten. Version 0.2 and earlier used keyword maps for all of the methods. 0.5 uses classes exclusively.

## Vulnerability Exception

Vulnerability Exceptions have been completely rewritten. Version 0.2 and earlier used keyword maps for all of the methods. 0.5 uses classes exclusively.
