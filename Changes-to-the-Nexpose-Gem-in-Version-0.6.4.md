Release 10 March 2014

There are no breaking changes in this release. This release brings in a number of new calls and options.

## Bug Fixes

Fills in several missing constants for filtering.

## New Features

Adds #test method to the SharedCredential class. This allows users to confirm a shared credential before saving, but will not work against loaded credentials.

Adds #group_assets method to the Connection class. This retrieves all the assets currently associated with a group. This information used to only be available for static asset groups via the gem. The method applies to static or dynamic groups.

Adds convenience methods for adjusting TCP and UDP ports on scan templates.

Adds console configuration class and methods, primarily useful for internal automation use, such as adjusting the default timeout for the console or the number of scan threads.