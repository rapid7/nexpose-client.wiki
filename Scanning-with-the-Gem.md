Here's a walk-through of how to scan, as of version 0.5.1 of the gem.

In order to keep verbosity to a minimum, all of the examples assume that the Nexpose module has been _included_:

    include Nexpose

As with all uses of the gem, in order to interact with a Nexpose console you will need an active, valid connection. The following line can be assumed for all code below:

    nsc = Connection.new('10.2.0.1', 'nxadmin', 'secret-password')
    nsc.login

## Scanning a Site

Nexpose scanning if focused around sites, so the simplest way to scan is to simply launch a site scan. If you have loaded the **Site** object, it has a _scan_ method.

    site = Site.load(nsc, 142)
    scan = site.scan(nsc)

Site scans can be launched without loading the **Site** object, by accessing the **Connection** directly.

    scan = nsc.scan_site(142)

This returns a **Scan** object, which has _id_ and _engine_ attributes. The ID can then be used to poll the current status of the scan. The engine ID can be useful when you are using a scan engine pool.

## Running an _ad hoc_ Scan

## Polling Scan Status

For many scripts, you may wish to track the current status of a scan, particularly if you are waiting to take another action when the scan completes. This example uses the **Scan** object returned from the launch scan call above. It will loop over the scan status until it is no longer running (which may not be what you want for long running scans).

    begin
      sleep(30)
      status = nsc.scan_status(scan.id)
    end while status == Scan::Status::RUNNING

## Scheduling Scans