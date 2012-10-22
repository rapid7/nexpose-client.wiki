Here's a walk-through of how to use a Site, as of version 0.1.0 of the gem.

As with all uses of the gem, in order to interact with a Nexpose console you will need an active, valid connection. The following line can be assumed for all code below:

    nsc = Connection.new('10.2.0.1', 'nxadmin', 'secret-password')
    nsc.login

In order to keep verbosity to a minimum, all of the examples also assume that the Nexpose module has been included:

    include Nexpose

## Get an existing Site configuration from a console

This will load in the configuration of an existing site. It can be used to modify or query the site. In the example below the engine that scans are run on and the scan template is changed.

    site = Site.load(nsc, 42)
    site.engine = 5
    site.scan_template = 'full-audit'
    site.save(nsc)

## Copy an existing Site

This will copy an existing Site configuration, keeping all data the same except for the site ID and the name. This can be useful for duplicating a common template. It also demonstrates how to add new assets to a site.

    site = Site.copy(nsc, 42)
    site.name = 'West Coast Web Servers'
    site.assets = []
    site.assets << HostName.new('wc-web.company.com')
    site.assets << IPRange.new('10.2.0.0', '10.2.0.5')
    site.assets << IPRange.new('10.2.0.24')
    site.save(nsc)

## Create a new Site from scratch

This example creates a new Site from scratch, launching a scan against the newly created site once it is complete.

    site = Site.new('BC Servers', 'full-audit-with-correlation')
    site.description = 'All servers in the BC domain. Using correlation scan template.'
    site.assets << IPRange.new('10.2.0.0', '10.2.2.128')
    site.save(nsc)
    site.scan(nsc)
