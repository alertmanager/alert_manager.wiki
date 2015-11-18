**Note:** The documentation for Alert Manager v2.0 has been relocated to http://docs.alertmanager.info/Documentation


# Frequently Asked Questions (FAQ)

## What is the difference between severity, impact, urgency and priority?
There are many naming standards to classify incidents. _Alert Manager_ follows ITIL framework naming, where priority is calculated from impact and urgency ( impact x urgency = priority ). To simplify configuration we use Splunk's alert serverity setting (or «alert.severity» property in savedsearches.conf) as the impact level. The urgency is taken from the incident configuration's default urgency setting, or, if the alert has a field urgency with a valid setting, from the alert's result. For alerts with multiple urgencies, the first urgency level is taken. Urgencies can be overridden manually after an incident has been created.

The incident's priority is calculated with the help of the alert_priority lookup table based on the alert's severity reps. impact and the inicident's urgency. The default matrix can be found [in a seperate wiki page](https://github.com/simcen/alert_manager/wiki/Impact---Urgency---Priority-translation-(Sample)).

## Why do I have to create a symbolic link in $SPLUNK_HOME/bin/scripts?
The alert manager script (alert_handler.py) is used "globally", so independent to an app. Alert scripts not bound to an app need to be place in $SPLUNK_HOME/bin/scripts. To ensure app updates of the alert manager getting correctly installed, we decided to leave to script itself in the app folder and just symlink it so it can be used from anywhere.

## How can I create a symbolic link under Windows?
1. Open a command prompt with administrative privileges (Start -> Type 'cmd' -> Right-click on cmd.exe -> Click 'Run as administrator'
2. Go to the $SPLUNK_HOME/bin/scripts directory:
`cd "C:\Program Files\Splunk\bin\scripts"`

3. Create symbolic link with "mklink":
`mklink alert_handler.py ..\..\etc\apps\alert_manager\bin\alert_handler.py`

## How should I understand users?
There are two main reasons why we are using _users_ in our app:

1. Incident assignment: Dispatch incident investigation tasks to other collegues
2. Notifications: Receive notifications at different stages by e-mail

## What is the difference between built-in and Alert Manager users?
**Built-in users** are traditional Splunk users. They can be used to re-assign incidents and receive notifications as long as the built-in user repository is activated (see User settings in the Alert Manager).

**Alert Manager users** are _virtual_ users configured in the Alert Manager only. The primary usage of these users is to represent user or group accounts outside of Splunk.

- Example 1: You wan't to notify or dispatch an incident to a Domain controller admin when a new Incident has been created, but the admin has no account in Splunk
- Example 2: You wan't to send a notification to a mailing list without having to create a dedicated Splunk user for this purpose.