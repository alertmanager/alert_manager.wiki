**Note:** The documentation for Alert Manager v2.0 has been relocated to http://docs.alertmanager.info/Documentation



# Introduction
E-Mail templates can be dynamically formatted using variables, loops and filters. We use Jinja2 to parse templates. It's template syntax is very similar to Django. See the [Template Designer Documentation](http://jinja.pocoo.org/docs/dev/templates/) for detailed instructions. 

# Where to save templates
E-Mail templates for the Alert Manager are kept as files in two different locations:
* $SPLUNK_HOME/etc/apps/alert_manager/default/templates
* $SPLUNK_HOME/etc/apps/alert_manager/local/templates

**Important:** Do not edit any templates in the default/templates/ location. Copy them first to local/templates/. We might ship updates to the templates in a any new release. Changes to templates in the default location get lost after an update!

# How to add a new templates
To add a new template to the Alert Manager, follow these steps:

1. Create the template file and save it with ".html" extension
2. Place the template file in $SPLUNK_HOME/etc/apps/alert_manager/local/templates
3. Go to the Alert Manager, open Settings > E-Mail Templates
4. Add a name for the template. Don't use white spaces or other special characters than "-" or "_" in the template name.
5. Select the content type of the template
6. Set a subject. **Note:** You can use variable substitution in the subject as well! (e.g. {{name}} for the name of the saved search or {{result.0.fieldname}} to include data from results)
7. Manually add a list of templates (space separated)
8. Click "Save Templates"

# Attachments
The Alert Manager notification system allows to attach static files to E-mail notifications. Attachment files should be stored at _$SPLUNK_HOME/etc/apps/alert_manager/local/templates_. 

## Embedded Attachments
If you for example wanted to include your company logo in the E-mail notification footer, you can embed any image or other attachment in the template using the "CID" notification.

**Example:**

1. Upload a file named "yourcompanylogo.png" to the Splunk server at _$SPLUNK_HOME/etc/apps/alert_manager/local/templates_
2. Add an image tag to the HTML E-mail template:
`<img src="cid:yourcompanylogo.png@splunk" alt="Your Company Ltd." /><br>`

**Note:** It's important to add the "@splunk" extension (or any other extension with a leading @-sign) in order to get the embedded attachments correctly working. Especially GMail doesn't display embedded images without this extension.

# Variables and Data
In order to customize your E-mail notifications, there are several variables and data arrays available to be used.

## Static Variables
<table>
<tr><td>{{alert_time}}</td><td>Epoch timestamp when the incident has been created</td></tr>
<tr><td>{{owner}}</td><td>Name of the user the incident is currently assigned to</td></tr>
<tr><td>{{name}}</td><td>Name of the alert (saved search)</td></tr>
<tr><td>{{alert.impact}}</td><td>Impact of the incident</td>
<tr><td>{{alert.urgency}}</td><td>Urgency of the incident</td>
<tr><td>{{alert.priority}}</td><td>Priority of the incident</td>
<tr><td>{{alert.expires}}</td><td>Time-to-live (TTL) of the incident</td>
<tr><td>{{app}}</td><td>Name of the app where the alert is saved in</td></tr>
<tr><td>{{category}}</td><td>Incident category from Incident Settings</td></tr>
<tr><td>{{subcategory}}</td><td>Incident subcategory from Incident Settings</td></tr>
<tr><td>{{tags}}</td><td>Incident Tags from Incident Settings</td></tr>
<tr><td>{{results_link}}</td><td>Link to the alert results</td></tr>
<tr><td>{{view_link}}</td><td>Link to the alert</td></tr>
<tr><td>{{server.version}}</td><td>Splunk version</td></tr>
<tr><td>{{server.build}}</td><td>Splunk build number</td></tr>
<tr><td>{{server.serverName}}</td><td>Server name of the machine sending the notification</td></tr>
</table>

## Results

Results are present as array named "**result**". The array can be looped with "for" loops (see Jinja2 documentation for detailed instructions).
<table>
<tr><td>{{result.0.myfieldname}}</td><td>Reference to the first occurence of myfieldname.</td></tr>
</table>

**Note:** When using "For each result" as trigger execute action, the "result" array only contains one entry, with the fields of the result. To access them, use "{{result.0.yourfieldname}}" (without quotes).