## 1. Data Ingestion Overview
The data ingestion process in this lab begins on the Windows 11 virtual machine, where Sysmon monitors system activity and generates detailed event logs. Windows also maintains its own Application, Security and System event logs.

The Splunk Universal Forwarder, installed on the Windows machine, collects the configured event channels and forwards the collected data to Splunk Enterprise running on the Ubuntu Server virtual machine.

Splunk Enterprise receives and indexes the forwarded events, making them available for searching, monitoring and security analysis through the Splunk Search interface.

### Data Flow
<img width="992" height="100" alt="dia" src="https://github.com/user-attachments/assets/0a6d60d2-c11b-4ae6-834a-285b53f7ea2a" />

2. Configured Data Sources

The Splunk Universal Forwarder is configured to collect the following Windows event channels from the Windows 11 endpoint:


## Troubleshooting Windows Event Log Collection

During the validation of Windows event log forwarding, it was discovered that Sysmon events/ windows system events were not appearing in the Splunk Enterprise endpoint index, 
even though Sysmon was successfully generating events on the Windows endpoint.

### Issue Identified

An investigation of the Splunk Universal Forwarder logs revealed the following error:

 ***Could not subscribe to Windows Event Log channel 'Microsoft-Windows-Sysmon/Operational' errorCode=5***

Windows error code 5 indicates Access Denied.

Proof: [Forwarder logs](https://github.com/user-attachments/assets/2a169ddb-1573-4299-9dae-560519c1a08a)

Further investigation showed that the Splunk Universal Forwarder service was running under the virtual service account:
NT SERVICE\SplunkForwarder

The Sysmon event channel permissions did not explicitly grant this account access to read the channel.

### Troubleshooting and Resolution
 - Inspected the Sysmon event channel permissions using: **wevtutil gl "Microsoft-Windows-Sysmon/Operational"**
 - Identified that the channel permissions included the Event Log Readers group, but the Universal Forwarder service account was not a member.
 - Added the Universal Forwarder service account to the local Event Log Readers group: **Add-LocalGroupMember -Group "Event Log Readers" -Member "NT SERVICE\SplunkForwarder"**
   
   Proof : [Service account membership](https://github.com/user-attachments/assets/d9c167ad-c095-42fb-b88b-c9b193937731)
 - Verified group membership: **Get-LocalGroupMember -Group "Event Log Readers"**
 - Restarted the Universal Forwarder service: **Restart-Service SplunkForwarder**
 - Rechecked the forwarder's internal logs to confirm that the Sysmon subscription error was no longer occurring.

### Outcome
The permission issue was resolved, and the Universal Forwarder successfully collected and forwarded the Windows event logs to Splunk Enterprise.
The following event sources were subsequently confirmed to be arriving in the endpoint index:
- Application
- Security
- System
- Microsoft-Windows-Sysmon/Operational

Proof: [Splunk Ingestion](https://github.com/user-attachments/assets/9f1043e3-b101-4c00-b2d6-6b032a2670b6)

This resolved the missing Sysmon telemetry and completed the Windows event log collection setup.

### Key Lesson
A successful Universal Forwarder installation and an enabled input configuration do not guarantee successful event collection. The service account must also have the necessary permissions to access the Windows event channels being monitored.



