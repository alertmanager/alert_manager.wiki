# Welcome
Welcome to the Alert Manager wiki.
There are a few important sub-pages we'd like to highlight:

1. [Installation Guide](https://github.com/simcen/alert_manager/wiki/Installation-Guide)
2. [Configuration Guide](https://github.com/simcen/alert_manager/wiki/Configuration-Guide)
2. [E-Mail Settings Guide](https://github.com/simcen/alert_manager/wiki/E-Mail-Settings-Guide)
3. [User Guide](https://github.com/simcen/alert_manager/wiki/User-Guide)
4. [Demo Data Configuration Guide](https://github.com/simcen/alert_manager/wiki/Demo-Data-Configuration-Guide)
5. [FAQ](https://github.com/simcen/alert_manager/wiki/Frequently-Asked-Questions-(FAQ))

# Introducing the «Alert Manager»
The Alert Manager adds simple incident workflows to Splunk. The general purpose is to provide a common app with dashboards in order to investigate fired alerts or notable events. It can be used with every Splunk alert and works as an extension on top of Splunk's built-in alerting mechanism. 

- Awareness of your current operational situation with the incident posture dashboard
- Analyze root cause of incidents with only a few clicks
- Review and adjust the urgency of incidents to improve operations scheduling
- Dispatch incidents to the person in charge
- Track and report incident workflow KPIs
- Tag and categorize incidents

## Features
- Works as scripted alert action to catch enriched metadata of fired alerts and stores them in a configurable separate index
- Each fired alert creates an incident
- Configured incidents to run well-known scripted alert scripts
- Reassign incidents manually or auto-assign them to specific users
- Change incidents to another priority and status
- Incidents can be configured to get auto-resolved when a new incident is created from the same alert
- Incidents can be configured to get auto-resolved when the alert's ttl is reached

## Limitations and Known Issues
- The alert manager doesn't work when 'alert mode' is set to 'once per result'. Use 'once per search'.
- E-mail notifications are currently not yet implented
- Currently only static priorities can be assigned to incidents. A future release will use entity priority information for urgency calculations.

## Roadmap
- Custom incident handlers to extend the alert manager’s functionality
- Custom e-mail notifications based on templates
- Incident enrichment with search data
- Urgency calculation based on entity priority information

See the [Full roadmap here](https://github.com/simcen/alert_manager/wiki/Roadmap-and-Feature-Requests).

# Who are we?
- [Simon Balz](https://github.com/simcen) (<simon@balz.me>), Senior IT Consultant and Splunk Enthusiast since 2007
- [Mika Borner](https://github.com/my2ndhead) (<mika.borner@gmail.com>), Senior IT Consultant and Splunk Enthusiast since 2006