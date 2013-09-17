Release pending.

There are no breaking changes in 0.5.2

Version 0.5.2 is backwards compatible with 0.5.0

## Bug Fixes

Report _config_id_ and _owner_ attributes were being parsed as strings when they are always integers.

## New Features
Add backup functionality to the gem, including listing out existing backups, initiating a backup or restore, and deleting existing backups from the system. Please note that backup and restore require Nexpose to reboot twice, and active connections will be lost once initiated.