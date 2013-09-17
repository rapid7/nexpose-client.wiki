Release 16 September 2013.

There are no breaking changes in 0.5.1

Version 0.5.1 is backwards compatible with 0.5.0

## Bug Fixes

Fixes an error in parsing sites when it has credentials. Affects the _Site#load_ method.

## New Features

Adds the **SharedCredential** class, allowing for creating, editing, and deleting shared credentials.

Adds constants to the **Credential** class. These constants, **Type** and **ElevationType**, are common to site credential and shared credential calls.

Adds scan status constants under **Scan::Status**.

Adds scheduling type constants under **Schedule::Type**.