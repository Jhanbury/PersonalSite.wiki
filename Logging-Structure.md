## Structure

All sites/workers and APIs will have a tag to identify where the log data is coming from.
This allows the log view to be filtered by application for easier access to information

## Technology

* We are using Serilog for the application Logs

### Enriching Logs per application Tags

Serilog allows you to add per application tags. This gives us the ability to differentiate logs by the following:
*  Application
*  App Version
*  Environment
