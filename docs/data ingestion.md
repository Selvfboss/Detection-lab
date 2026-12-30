## Troubleshooting Windows Event Log Collection

During the validation of Windows event log forwarding, it was discovered that Sysmon events/ windows system events were not appearing in the Splunk Enterprise endpoint index, 
even though Sysmon was successfully generating events on the Windows endpoint.

**Issue Identified**

An investigation of the Splunk Universal Forwarder logs revealed the following error:

**Could not subscribe to Windows Event Log channel**
**'Microsoft-Windows-Sysmon/Operational'**

**errorCode=5**
