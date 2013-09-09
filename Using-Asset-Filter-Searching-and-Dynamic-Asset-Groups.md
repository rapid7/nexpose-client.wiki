Here's a walk-through of how to use Asset Filters and Dynamic Asset Groups, which build upon Asset Filtering. This walk-through is valid as of version 0.5.0 of the gem.

In order to keep verbosity to a minimum, all of the examples assume that the Nexpose module has been _included_:

    include Nexpose

As with all uses of the gem, in order to interact with a Nexpose console you will need an active, valid connection. The following line can be assumed for all code below:

    nsc = Connection.new('10.2.0.1', 'nxadmin', 'secret-password')
    nsc.login

# Asset Filtering

## Single Criterion Search

If you simply wish to search based upon a single criterion, you can use the _filter_ method. This will return all assets with "linux" in the OS name.

    assets = nsc.filter(Search::Field::OS, Search::Operator::CONTAINS, 'linux')

## Multiple Criteria Searches

For more complex queries, you'll want to build up the search criteria. Here is a search for all Linux assets which are also running SSH. By default, the search will try to match all criteria.

    linux = Criterion.new(Search::Field::OS, Search::Operator::CONTAINS, 'linux')
    ssh = Criterion.new(Search::Field::SOFTWARE, Search::Operator::CONTAINS, 'ssh')
    criteria = Criteria.new([linux, ssh])
    assets = nsc.search(criteria)

If you wish to search for "any" criteria, you need to qualify the match when creating the criteria. This searches for any assets with PHP or Apache vulnerability findings.

    php = Criterion.new(Search::Field::VULNERABILITY, Search::Operator::CONTAINS, 'php')
    apache = Criterion.new(Search::Field::VULNERABILITY, Search::Operator::CONTAINS, 'apache')
    criteria = Criteria.new([php, apache])
    assets = nsc.search(criteria, 'OR')

# Dynamic Asset Groups

## Saving a New Group