This is a break-down of the breaking API changes between versions 0.9.x and 1.0. It should aid in converting existing scripts which you may have written. I've tried to organize these by which ones are most likely to affect existing code. This document does not extensively cover wholly new features introduced in the 1.0 version of the gem.

TODO: Fill this in
## Site

## Schedule

## Credential

## Alert
Removed the Alert class. The _Alert_ class is no longer needed to create syslog, snmp, or smtp alerts.

## SyslogAlert
Moving fields from _Alert_ class to classes _SyslogAlert_.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The methods _parse()_ and _to_xml_ were removed.

## SNMPAlert
Moving fields from _Alert_ class to classes _SNMPAlert_.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The methods _parse()_ and _to_xml_ were removed.

## SMTPAlert
Moving fields from _Alert_ class to classes _SMTPAlert_.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The methods _parse()_ and _to_xml_ were removed.

The field _limit_text_ was renamed to _verbose_.