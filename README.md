# Okta_Threat_Hunting_Notebook

## Background
This repo contains an updated and modified version of the Okta Threat Hunting Notebook based on the Guardians of Identity talk from 2024.

This work was originally presented as part of a conference talk by @kaiiyer [Original Source](https://github.com/kaiiyer/okta-threat-hunting/tree/main)

I have refactored the project and added custom queries along with some hunt ideas from Okta themselves [Additional Source](https://github.com/okta/customer-detections/tree/master/hunts)


## How does this differ from the original?
This is a heavily modified and fixed version of the original project.

The code has been customized to ingest Okta Log's from Big Query in one-shot so no additional work for the analyst.

Note: *If your logs are stored in a differend DB and/or schema, simply update the SQL query in the ingest cell and match column names.*

I also added reference comments, documentation, rationale, references and additional hunting ideas.

The original version used CSV's and loaded logs in that were relevant to each code block which is not ideal for continued usage.

Instead of relying on multiple CSV imports of logs, we now dynamically query the database only once and leverage filters for each cell to grab the relevant events for us.


## I would like to contribute to this project:
Great, please submit a PR or open an Issue.


## References
- https://github.com/kaiiyer/okta-threat-hunting/
- https://developer.okta.com/docs/reference/api/system-log/
- https://sec.okta.com/shareddetections
- https://help.okta.com/oie/en-us/content/topics/identity-engine/oie-get-started.htm
- https://www.rezonate.io/blog/okta-logs-decoded-unveiling-identity-threats-through-threat-hunting/
- https://www.rezonate.io/blog/okta-threat-hunting-auditing-okta-logs-part-2/
- https://medium.com/threatpunter/okta-threat-hunting-tips-62dc0013d526
- https://research.splunk.com/application/71ad47d1-d6bd-4e0a-b35c-020ad9a6959e/


## Version
- Status: Version 1.0.2025
- Author: @frankgraziano
- Original: https://github.com/kaiiyer
- Updated : 8/2025
- Original: 2/2024
