# Frequently Asked Questions (FAQ)
## Why do I have to create a symbolic link in $SPLUNK_HOME/bin/scripts?

## How can I create a symbolic link under Windows?
1. Open a command prompt with administrative privileges (Start -> Type 'cmd' -> Right-click on cmd.exe -> Click 'Run as administrator'
2. Go to the $SPLUNK_HOME/bin/scripts directory:
`cd "C:\Program Files\Splunk\bin\scripts"`

3. Create symbolic link with "mklink":
`mklink alert_handler.py ..\..\etc\apps\alert_manager\bin\alert_handler.py`
