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
6. Set a subject. **Note:** You can use variable substitution in the subject as well! (e.g. {{name}} for the name of the saved search)
7. Manually add a list of templates (space separated)
8. Click "Save Templates"

# Attachements
The Alert Manager notification system allows to attach static files to E-mail notifications. Attachement files should be stored at _$SPLUNK_HOME/etc/apps/alert_manager/local/templates_. 

## Embedded Attachments
If you for example wanted to include your company logo in the E-mail notification footer, you can embed any image or other attachment in the template using the "CID" notification.

**Example:**
1. Upload a file named "yourcompanylogo.png" to the Splunk server at _$SPLUNK_HOME/etc/apps/alert_manager/local/templates_
2. Add an image tag to the HTML E-mail template:
`<img src="cid:yourcompanylogo.png@splunk" alt="Your Company Ltd." /><br>`

**Note:** It's important to add the "@splunk" extension (or any other extension with a leading @-sign) in order to get the embedded attachments correctly working. Especially GMail doesn't display embedded images without this extension.

# List of available variables
<table>
<
</table>