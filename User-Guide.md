**Note:** The documentation for Alert Manager v2.0 has been relocated to http://docs.alertmanager.info/Documentation

# Introduction
This chapter describes the user interface of _Alert Manager_. The user interface consists of the incident posture and reporting functionality.

# Incident Posture
The incident posture is used to give an overview about incidents. 

![Incident Posture](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_posture.png)

## Incident Trends
The top part of the incident posture shows all open incidents within the selected time range. The number of open incidents are split into ITIL priority levels (informational, low, medium, high and critical). A small number prefixed with a positive/negative sign, displays the difference of open incidents compared to the previous time period. 

E.g. if the time-picker is set to "Last 24 hours", the increase/decrease of the count of open incidents compared to the previous 24 hours of the selected timerange is displayed. 

An arrow shows if the trend is increasing or decreasing.

## Recent Incidents
The lower section of the incident posture shows information about incidents. A filter can be applied to the search results.

For each incident, additional details can be displayed by clicking on the arrow icon in the `i` column. A detail view is then opened.

This view shows meta-data about the incident (Details), the Alert Description, as well as table containing information about status changes of the incident (History).

![Incident Posture Details](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_posture_details.png)

To edit the owner, status or urgency of the incident press the edit icon ![Edit Icon](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/edit_icon.png). This will open a dialogue window, where the urgency, owner or status can be changed. Optionally a comment can be added.

![Incident Posture Edit](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/edit_incident.png)

## Drilldown
Drilldowns can be used to find information about the cause of an incident. There are two ways to run drilldowns.

Klicking on an event, opens a in-page drilldown table below the "Recent Incidents"-table. This works as long as the alert's results are available (depending on the TTL setting of the alert).

![Incident Posture Drilldown](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_posture_drilldown.png)

Alternatively, the original search can be run again by clicking on the looking glass icon ![Looking glass icon](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/looking_glass_icon.png). This is helpful for root cause analysis, when the cause for an incident is not fully clear and further investigation have to be done based on the actual events.

# Reports 
_Alert Manager_ contains a set of reports to get an overview about incidents and also for basic KPI reporting.

## Incident Overview

The incident overview dashboard shows a timechart about incidents a user-defined timerange.

The timechart can be split by alert, category, impact, status, urgency, priority and owner.

Three charts show incidents by priority, status and owner over the selected time-range.

![Incident Overview](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_overview.png)

## State Transitions
The state transitions dashboard shows incident transition information as a Sankey visualisation.

Hovering over the status shows the number of incidents passing/reaching that state.

The dashboard allows filtering of incidents by attribute and by time-range.

![State Transitions](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/state_transitions.png)

## KPI Report - Resolved Incidents

The KPI report "Resolved Incidents" shows basic KPIs about resolved incidents. The average duration until an incident is solved can be displayed, as well as the number of resolved incidents.

KPIs can be reported over a user-defined time-range, the resolve-type and a set of series and split-by clauses (alert, category, urgency, owner).

The KPIs are presented as charts and tables.

![KPI Report - Resolved Incidents](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/kpi_report_resolved_incidents.png)

## KPI Report - Incident Status

The KPI report "Incident Status" shows basic KPIs over incident status changes and incidents, that have been for a long time in status new are shown in a table. 

The average duration KPI chart can be adjusted and filtered by time-range, status. The chart can by adjusted by setting a split-by value (alert, category, urgency and owner).

![KPI Report - Incident Status](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/kpi_report_incident_status.png)

# Data Model
_Alert Manager_ delivers its own datamodel `Alert Manager`. The data model objects can be directly accessed through the App's Pivot menu.

![Datamodel](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/data_model.png)