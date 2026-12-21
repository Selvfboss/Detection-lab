### Section 1: Architecture Overview

- Ubuntu Server hosts Splunk Enterprise.
- Windows 11 acts as the monitored endpoint.
- Sysmon generates detailed endpoint telemetry based on config file.
- Splunk Universal Forwarder collects and forwards logs to Splunk.
- VirtualBox provides the virtualization environment which serves as our home lab.

NB: **Sysmon and Universal Forwarder are separate components. Sysmon generates telemetry and the forwarder transports it.**


### Section 2: Infrastructure

| Component                               | Specifications        |
|-----------------------------------------------|----------------------------|
| Hypervisor        | VMware Workstation
| SIEM Server  | Ubuntu Server 26.04.1 LTS
| SIEM Platform     | Splunk Enterprise
| Endpoint  | Windows 11
| Endpoint Monitoring                | Sysmon, Windows Event Log
| Log Forwarding/ Detection | Splunk Universal Forwarder / SPL (Search Processing Language)


### Section 3: Network architecture

Used two network interfaces in the home lab. Why?
- NAT: Provides internet connectivity to the virtual machines.
- Host-only: Allows communication between the Ubuntu (192.168.44.128)  and Windows (192.168.44.131) virtual machines.

### Ubuntu Network configuration
<img width="737" height="486" alt="ubuntu ip config" src="https://github.com/user-attachments/assets/ff873faf-c8ca-437b-8865-15dbe5ae07e5" />

 ### Windows Network Configuration
<img width="1245" height="752" alt="windows ip config" src="https://github.com/user-attachments/assets/a3f3e471-bb5e-47d5-ae12-6576521aede0" />


### Section 4: Data Flow
- Windows generates system activity.
- Sysmon/ Windows Event Log records relevant activity.
- Splunk Universal Forwarder collects the configured event logs.
- Forwarder sends the logs to Ubuntu.
- Splunk indexes and makes the events searchable.
- Detection rules analyse the collected data.

### Section 5: Diagram depicting the lab architecture
<img width="1558" height="254" alt="vms drawio (3)" src="https://github.com/user-attachments/assets/1f9d3697-c063-4bfe-8f89-10a0ed6b83c7" />



   
