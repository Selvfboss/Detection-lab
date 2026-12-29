## 1. Introduction
This document outlines the installation and configuration of the software components used in the SOC Detection Engineering Lab.
It covers the deployment of Splunk Enterprise on the Ubuntu Server and the configuration of endpoint monitoring and log forwarding on the Windows machine.



## 2. Splunk Enterprise Installation

### 2.1 Installation Overview

Splunk Enterprise was installed on the Ubuntu Server to serve as the centralized platform for security event collection, indexing, searching and analysis.

**Verfication :** [splunk-version](https://github.com/user-attachments/assets/74bd096f-3587-437f-87ed-42853eab8d3d)

### 2.2 Splunk Service Verfication
The Splunk service was checked on the ubuntu server to confirm that it was running successfully before access on the windows vm.

**Verification :** [splunk-status](https://github.com/user-attachments/assets/7041f197-94d2-4378-bed9-1c5682e40476)

### 2.3 Splunk Web Interface Access
Following the installation of Splunk Enterprise on the Ubuntu Server, the Splunk Web Interface was accessed from the Windows 11 virtual machine.

This verified that the Splunk web service was reachable over the configured virtual network.

**Access Details:**
- Hosting Machine: Ubuntu Server
- Accessing Machine: Windows 11
- Interface: Splunk Web
- Access Method: Web Browser
- URL: http://192.168.44.128:8000

**Verification :**
[splunk web-interface](https://github.com/user-attachments/assets/b6aabdcf-bd69-474c-8cab-97784b82db60)


## 3. Sysmon Installation and Configuration

### 3.1 Installation Overview
Microsoft Sysmon (System Monitor) was installed on the Windows 11 endpoint to provide detailed monitoring of system activity.

**Installation details**
- Sysmon version : 15.22
- Source : Microsoft Sysinternals

### 3.2 Configuration
Sysmon was configured using the sysmonconfig-export.xml configuration file obtained from the https://github.com/SwiftOnSecurity/sysmon-config/tree/master.
The configuration provides security-focused event monitoring by defining which system activities should be logged and which routine activities should be excluded to reduce unnecessary event generation.

Monitoring Scope

The configuration covers the following security-relevant activities and more.

- Process Monitoring: Process creation and termination, including command-line arguments and parent process information.

- Network Monitoring: Selected outbound and inbound network connection activity initiated by processes.

- File System Monitoring: File creation, changes to file creation timestamps and NTFS alternate data stream creation.

- Registry Monitoring: Registry key creation, deletion, modification and renaming.

- Process Interaction: Inter-process access and remote thread creation, which may provide evidence of process injection.

- DNS Monitoring: DNS queries initiated by processes, subject to configured exclusions.

- Configuration Monitoring: Changes to the active Sysmon configuration.


**Verification : As shown by the screenshots below** 

- sysmon is operational 
[Sysmon status verification](https://github.com/user-attachments/assets/58934a49-e4ef-4de2-9f7c-12fbaa80671e)

- Monitoring scope
[Scope](https://github.com/user-attachments/assets/551f2831-e923-48c6-a34b-bb8c29514f7b)

<img width="1372" height="457" alt="image" src="https://github.com/user-attachments/assets/c399f636-a392-4d53-a1ed-f73a74c5c16e" />
<img width="1360" height="442" alt="image" src="https://github.com/user-attachments/assets/a3e8b977-df0e-486c-8baf-fa698c996fa4" />


## Splunk Universal Forwarder Installation and Configuration

### Installation Overview
Purpose of the universal forwarder is to send endpoint logs to the splunk server hosted on the ubuntu vm. The forwarder serves as the data collection component of the lab, enabling Windows event logs and Sysmon telemetry to be sent to Splunk Enterprise for centralised monitoring and analysis.

- Verion: 10.9.0.3
- Installation method: Via .msi installer
- Configuration Directory: etc\system\local\

**Verification:**<img width="982" height="191" alt="forwarder version and status" src="https://github.com/user-attachments/assets/51bfcbc7-c0a7-4f06-b351-c49d5d39ef63" />







