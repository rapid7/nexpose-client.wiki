This is a break-down of the breaking API changes between versions 0.9.x and 1.0. It should aid in converting existing scripts which you may have written. I've tried to organize these by which ones are most likely to affect existing code. This document does not extensively cover wholly new features introduced in the 1.0 version of the gem.

## Removal of methods
The _parse(xml)_ and _to_xml_ methods were removed from the following classes:
* Site
* SyslogAlert
* SNMPAlert
* SMTPAlert

## Moved classes to Nexpose::WebCredentials module.
We moved the following classes to the _Nexpose::WebCredentials_ module:
* Header
* Headers
* Field
* HTMLForm
* HTMLForms

## Site
The field _scan_template_ was renamed to _scan_template_id_.

The field _engine_ was renamed to _engine_id_.

The field _assets_ was renamed to _included_addresses_.

The field _exclude_ was renamed to _excluded_addresses_.

The field _credentials_ was renamed to _site_credentials_.

The field _criteria_ was renamed to _search_criteria_.

The field _discovery_connection_id_ was renamed to _discovery_config_.

The field _is_dynamic_ was removed. Users no longer needs to explicitly declare a site to be dynamic. Users can still determine whether site is dynamic by using the _is_dynamic?_ method.

The method _save_dynamic_criteria()_ was removed. Users can save search criteria using the _save()_ method.

The method _load_dynamic_attributes()_ was removed. Users can load search criteria using the _load()_ method.

The method _\_append_shared_creds_to_xml(connection, xml)_ was removed. Users can set shared scan credentials using the _shared_credentials_ field.

## Schedule
The field _template_ was renamed to _scan_template_id_.

Added the scan template as an optional parameter to the constructor.

The method _start_ now returns a Time rather than a String.

## SiteCredential
The parameter list for method _self.for_service()_ was altered to include the required field _name_. The parameter list was also reordered from:

    SiteCredential::for_service(service, user, password, realm, host, port)

to:

    SiteCredential::for_service(name, id, desc, host, port, service)

The field _blob_ was removed.

## Alert
Removed the Alert class. The _Alert_ class is no longer needed to create syslog, snmp, or smtp alerts.

## SyslogAlert
Moving fields from _Alert_ class to classes _SyslogAlert_.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

## SNMPAlert
Moving fields from _Alert_ class to classes _SNMPAlert_.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

## SMTPAlert
Moving fields from _Alert_ class to classes _SMTPAlert_.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The field _limit_text_ was renamed to _verbose_.