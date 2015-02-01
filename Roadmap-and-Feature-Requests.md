# Roadmap 
# Milestone v1.0
* Enrich alert with fields from search
	- Incident enrichment with fields from underlying alert results for more accurate incident filtering (e.g. list all incident related to a specific host)
* E-Mail notifications based on templates

# Milestone v1.1
* Use ITIL naming for impact, urgency and status
* Fix Per-Result-Alerting

# Milestone v1.2
* Custom incident handler
	- Add custom python code whenever alert events occur, such as create new incident, assign to another user or change status and priority
	- Manage external ticketing systems

# Feature Requests
# Prio 1
*

# Prio 2
* Add detailed permission schema
	- Support for capabilities so different Alert Manager roles may be configured 
	- Respect permissions on alerts and user them in the alert manager
	- Define capabilities to control alert manager access
	- Integrate well-known Splunk permissions from alerts (saved searches)

# Unsorted
* Support for customized workflow