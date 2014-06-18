Release 18 June 2014

This release adds a dependency on [nokogiri (鋸)](https://rubygems.org/gems/nokogiri).

Two methods in this version of the gem are not backwards compatible.
* The Connection#find_vuln_check method requires that the Nexpose console be on at least version 5.9.16.
* This version of the gem is required to download certain HTML reports via the AdhocReportConfig#generate method. This issue only affects newer report templates in the HTML format, such as "Top Remediations", "Top 10 Assets by Vulnerabilities", etc.

## Bug Fixes

An internal method introduced a Ruby 2.0 method call which would break clients using Ruby 1.9.3. Because the gem still supports 1.9.3, the method was refactored to not depend on the unsupported method.