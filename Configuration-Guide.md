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


### Severity, Priority and Urgency

### Auto Assignment

### Auto Resolve

### Alert Scripts

### Categorization

# Configure Alerts

# Configure Incident Settings

