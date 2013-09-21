Release 19 September 2013.

We don't expect the changes in 0.5.2 to be breaking changes. The conversion of report _config_id_ and _owner_ attributes could break scripts that depend upon String behavior over Fixnum, such as using strict equality operators.

Version 0.5.2 is backwards compatible with 0.5.0

## Bug Fixes

Report _config_id_ and _owner_ attributes were being parsed as strings when they are always integers.

Report names containing XML entities (like &) can now be saved through the gem.

Fixes _IPRange_ comparison methods. When calling _Site#assets_ and then checking for _include?_ when there are a mix of _IPRange_ and _HostName_ in the assets could fail to compare.

## New Features
Add backup functionality to the gem, including listing out existing backups, initiating a backup or restore, and deleting existing backups from the system. Please note that backup and restore require Nexpose to reboot twice, and active connections will be lost once initiated.