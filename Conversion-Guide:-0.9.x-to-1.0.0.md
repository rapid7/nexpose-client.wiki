This is a break-down of the breaking API changes between versions 0.9.x and 1.0. It should aid in converting existing scripts which you may have written. I've tried to organize these by which ones are most likely to affect existing code. This document does not extensively cover wholly new features introduced in the 1.0 version of the gem.

TODO: Fill this in
## Site

## Schedule

## Credential

## Alert
Removed the Alert class. The __Alert__ class is no longer needed to create syslog, snmp, or smtp alerts.

## SyslogAlert
Moving fields from __Alert__ class to classes __SyslogAlert__.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The methods __parse()__ and __to_xml__ were removed.

## SNMPAlert
Moving fields from __Alert__ class to classes __SNMPAlert__.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The methods __parse()__ and __to_xml__ were removed.

## SMTPAlert
Moving fields from __Alert__ class to classes __SMTPAlert__.

Constructor parameters were altered to include all required fields. Optional fields were given default values.

The methods __parse()__ and __to_xml__ were removed.

The field __limit_text__ was renamed to __verbose__.