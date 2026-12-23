### 1. Introduction
This document outlines the installation and configuration of the software components used in the SOC Detection Engineering Lab.
It covers the deployment of Splunk Enterprise on the Ubuntu Server and the configuration of endpoint monitoring and log forwarding on the Windows machine.



## Splunk Enterprise Installation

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


## Sysmon Installation


