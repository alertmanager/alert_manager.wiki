**Note:** The documentation for Alert Manager v2.0 has been relocated to http://docs.alertmanager.info/Documentation


# Introduction
One of the Alert Manager's key features is the ability to send e-mail notifications at different stages in the incident process. It allows to full white-label e-mails based on templates and make them organizable.
At this point, it's important to understand the relation between the settings:
- **E-Mail Templates** define the message to be sent with a from address, a subject, the content type and finally the message body which is located in a file-based template.
- **E-Mail Settings** link templates to alerts and whose actions.

# Configure E-Mail Templates
Open the **E-Mail Settings** view in the Alert Manager app and scroll down to the **E-Mail Templates** panel.

**IMPORTANT**: Since there is a known-limitation, you have to load the default template once before you're able to send notifications. To do so, just click "Save Templates" without any modification. This will create an entry for the "notify_user" default template in the KV store.

## Modify default templates
It's possible to modify the default templates. Just add your personal settings to the configuration table in the **E-Mail Templates** panel and hit "Save Templates".

To modify the message body template, make a copy of the template first:

1. Go to $SPLUNK_HOME/etc/apps/alert_manager/default/templates
2. Copy the template you want to modify to $SPLUNK_HOME/etc/apps/alert_manager/local/templates
3. Modify and save the template file (e.g. notify_user.html) only on the local/templates folder

## Create new templates
To add new templates, follow these steps:

1. Create a new file with ".html" extension (without quotes) and place it under $SPLUNK_HOME/etc/apps/alert_manager/local/templates
2. Reload the **E-Mail Settings** page and scroll down to the **E-Mail Templates** panel
3. Add a new row with a right-click on an existing row and click "Insert row below"
4. Fill all the cells with your personal settings
5. Click "Save Templates"

**Notes:**
- The "email_from" field can contain either an email address only, e.g. "foo@bar.com" (without quotes), or a full-qualified SMTP from-address including a name, e.g. "Foo Bar <<foo@bar.com>>" (without quotes)
- The "email_subject" string will be parsed as Django template as well, so it can contain tokens

## Token Usage in Template Files

The E-mail Template files are parsed with the Django Template framework, so it's possible to use the Django template language. Refer to the [Django documentation](https://docs.djangoproject.com/en/1.7/ref/templates/) for detailed instructions.
Basically you can use **tokens** to personalize the templates. Currently, these tokens are available:

<table>
<tr><td>{{alert_time}}</td><td>Time when the incident has been created</td></tr>
<tr><td>{{alert}}</td><td>Name of the alert (saved search)</td></tr>
<tr><td>{{owner}}</td><td>Name of the user the incident has been assigned to</td></tr>
<tr><td>{{app}}</td><td>Name of the app where the alert is saved in</td></tr>
<tr><td>{{category}}</td><td>Incident category from Incident Settings</td></tr>
<tr><td>{{subcategory}}</td><td>Incident subcategory from Incident Settings</td></tr>
<tr><td>{{tags}}</td><td>Incident Tags from Incident Settings</td></tr>
<tr><td>{{results_link}}</td><td>Link to the alert results</td></tr>
<tr><td>{{view_link}}</td><td>Link to the alert</td></tr>
</table>

**Note:** Currently, the tokes have to be surrounded by {{ ... }} instead of $...$ as it's common by Splunk. We are aware of this situation and will provide a solution in upcoming releases. We are also aware, that not all of the tokens available by Splunk's alert e-mail mechanism (http://docs.splunk.com/Documentation/Splunk/6.2.1/Alert/Setupalertactions#Tokens_available_for_email_notifications) are available. Those will be available as well in a future release of the Alert Manager.

# Configure E-Mail Settings
In order to link E-Mail templates to alert and whose actions, refresh the **E-Mail Settings** page first after configuring the templates.

If you already have configured Incident settings for your alerts (check the **Incident Settings** page), the alerts should already appear in the **E-Mail Settings** panel. If they don't show up, configure the Incident settings first.

As soon as the alerts appear in the **E-Mail Settings** panel, you can select a template with the dropdown for each action (e.g. "notify_user_template"). Click "Save Settings" to save your selection.

**Note:** Initially, you have to configure _all_ alerts and templates to be able to save the settings.

## Available Actions ##
Currently, the Alert Manager supports these actions / stages in the incident process, where e-mail can be sent.
For some actions, additional conditions must be satisfied, unless an e-mail will be sent by the Alert Manager.

<table>
<tr><td><strong>Action name</strong></td><td><strong>Additional conditions</strong></td><td><strong>Description</strong></td></tr>
<tr><td>notify_user</td><td>Enable "notify_user" for users (see the User Settings page)</td><td>Send an e-mail notification whenever an incident has been created and assigned or auto-assigned to a user</td></tr>
</table>

