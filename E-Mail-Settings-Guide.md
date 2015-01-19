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



# Configure E-Mail Settings