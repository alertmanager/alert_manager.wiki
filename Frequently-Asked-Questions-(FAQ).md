# Frequently Asked Questions (FAQ)

## What is the difference between severity, priority and urgency?
The severity is taken from the alert («alert.severity» property in savedsearches.conf). 
Additionaly, each incident needs to be configured with a priority. For newly created incidents, the alert manager uses the priority specified in the incidents settings (or the default priority from the app setup if the aren't incident settings for that alert). Later, the priority can be changed using the incident posture dashboard.
The combination of «severity» and «priority» results in «urgency». Those resulting combinations can be found [in a seperate wiki page](https://github.com/simcen/alert_manager/wiki/Severity---Priority---Urgency-translation-(Sample)).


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