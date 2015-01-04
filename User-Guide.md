# Introduction
This chapter describes the user interface of _Alert Manager_. The user interface consists of the incident posture and reporting functionality.

# Incident Posture
The incident posture is used to give an overview about incidents. 

![Incident Posture](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_posture.png)

## Incident Trends
The top part of the incident posture shows all open incidents within the selected time range. The number of open incidents are split into urgency levels (informational, low, medium, high and critical). A small number prefixed with a positive/negative sign, displays the difference of open incidents compared to the previous time period. 

E.g. if the time-picker is set to "Last 24 hours", the increase/decrease of the count of open incidents compared to the previous 24 hours of the selected timerange is displayed. 

An arrow shows if the trend is increasing or decreasing.

## Recent Incidents
The lower section of the incident posture shows information about incidents. A filter can be applied to the search results.

For each incident, additional details can be displayed by clicking on the arrow icon in the `i` column. A detail view is then opened.

This view shows meta-data about the incident (Details), as well as table containing information about status changes of the incident (History).

![Incident Posture Details](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_posture_details.png)

To edit the owner, status or priority of the incident press the edit icon ![Edit Icon](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/edit_icon.png). This will open a dialogue window, where the priority, owner or status can be changed. Optionally a comment can be added.

![Incident Posture Edit](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_posture_edit.png)



# Reports 


## Incident Overview
![Incident Overview](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/incident_overview.png)
## State Transitions
![State Transitions](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/state_transitions.png)

## KPI Report - Resolved Incidents
![KPI Report - Resolved Incidents](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/kpi_report_resolved_incidents.png)

## KPI Report - Incident Status
![KPI Report - Incident Status](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/kpi_report_incident_status.png)

# Data Model
![Datamodel](https://github.com/simcen/alert_manager/blob/gh-pages/images/wiki/datamodel.png)