# Introduction

The _Alert Manager_-App's main purpose is to extend Splunk's core alerting functionality with sophisticated incident workflows and reporting.

_Alert Manager_ can be also used to replace existing workflow solutions (eg. Incident Review in Enterprise Security).

## Alert Manager core concepts 

_Alert Manager_ is built on top of Splunk's core alerting functionality, utilizing its main functionality. Instead of just doing a "fire and forget" action on the alert, _Alert Manager_ will store the state of an alert as an incident in a KV store.

_Alert Manager_ was designed to easily integrate into existing environments by just adding a Alert Script to alerts that should be managed and adding the alert_manager role to the users that use the app or send alerts to the app. Existing Alert Scripts can be integrated by _Alert Manager_'s pass-through capability.

### Alerts & Incidents

It is important, to distinguish between the terms alerts and incidents. 

The term alert is used for alerts triggered by a Splunk scheduled search. Alert metadata is indexed by default into an index named _alerts_.

The term incident is used for enriched metadata around the alert. The data is stored in a KV store and some metadata is enriched using lookup tables (for dynamic customizations).

Incidents are stored with metadata such as alert_time, job_id, owner, status, priority, ttl, etc.

### Incident Settings
To define, which alerts should create incidents within _Alert Manager_ , select the item _Incident Settings_ under the _Settings_ menu.

### Categorization
Categorization is used to group incidents. Categorization can be used to filter incidents on the Incident Posture dashboard and run category statistics. There are two attributes can be used: category and subcategory.  

### Tags
For more complex environments, incidents can be tagged with an arbitrary number of tags. Incidents can be filtered on the Incident Posture.

### Severity, Priority and Urgency
The incident's urgency is calculated using the alert's severity and the incident's priority setting. This is based on a lookup table named alert_urgencies. A sample lookup table has been provided. 

$APP_HOME/lookup/alert_urgencies.csv.sample:
severity,priority,urgency
unknown,unknown,low
unknown,low,low
unknown,medium,low
...
informational,high,informational
informational,critical,informational
...
low,high,medium
low,critical,medium
...
fatal,high,critical
fatal,critical,critical

To adjust the urgencies, create a new lookup table $APP_HOME/lookup/alert_urgencies.csv and edit $APP_HOME/local/transforms.conf to point to this new lookup table.

### Alert Scripts
_Alert Manager_ uses Splunk's built-in alert script facility. To still allow further or existing alert scripts to run, _Alert Manager_ passes through all shell option to an optional alert script.

### Auto Assignment
_Alert Manager_ allows incidents to be automatically assigned to owners. If no owner is selected, a default owner is assigned ( defined under Global Settings ). Owners can be selected amongst user defined under User Settings.

### Auto Resolve

#### Auto TTL Resolve


# Configure Alerts

# Configure Incident Settings
By default, the table shows all alerts that are managed by _Alert Manager_ (indicated by the _key column). Depending on the App context drop-down selection, alerts that are readable by the logged in user's role, are displayed. Unmanaged alerts do not yet have a _key set.  

To configure an unmanaged alert to be managed, the App context where the alert resides in needs to be selected. All alerts in the app context will be displayed in the table. If there are alerts that, are superfluous, they can be deleted by right-clicking on the table and selecting _Remove row_.

To store the new incident configuration, _Save settings_ has to be selected. Before or after saving, further customization of the incident can be applied.

## Category and Subcategory
A category and a subcategory can be defined for every incident.

## Tags
Tags have to be entered as a space separated list.

## Priority
A priority can be assigned to an alert. Following values are available: unknown, low, medium, high, critical.

## Alert Scripts
An alert script placed under $SPLUNK_HOME/bin/scripts/

## Auto Assignment
Checkbox to enable/disable auto-assignment. If auto_assigned is enabled under column auto_assign, the incident will be assigned to the value in column auto_assign_owner.

## Auto Resolve
If auto_ttl_resolve is selected, the incident will be closed, after the alert has expired.

If auto_previous_resolve is selected, previously opened incident with the same alert name, and status new will be automatically resolved.
