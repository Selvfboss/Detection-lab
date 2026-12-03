# 1. Home Lab Infrastructure

## Hypervisor
Hypervisor: VMware Worksatation

Purpose: To create and manage the virtual machines used in the lab.

## Virtual Machines
Ubuntu Server - Purpose is to host the ELK stack

Windows VM - Purpose is to generate endpoint security telemetry

## VM Specification (screenshots)
<img width="1202" height="696" alt="WinVM" src="https://github.com/user-attachments/assets/ebc3f1ff-f5bd-4bed-989a-f1fcd0afa3f1" />

<img width="1271" height="875" alt="ububtuVm" src="https://github.com/user-attachments/assets/1c7cd079-47b6-4a01-9662-a8c164bc71ba" />


# Technology Selection and Design Decisions
1. Why ELK Stack Was Selected

The Elastic Stack was selected as the central logging and analysis platform for this project because it provides the tools needed to collect, store, search and visualize security events.

Elasticsearch provides log storage and search capabilities, while Kibana provides an interface for analysing events, building visualizations and investigating suspicious activities.

The platform provides a suitable environment for developing practical skills in security monitoring and detection engineering.

2. Why Logstash Was Excluded

Logstash was excluded from the initial architecture to keep the lab simple and reduce unnecessary resource consumption.

Since the initial objective is to collect Windows endpoint logs and forward them to Elasticsearch, an additional processing layer is not currently necessary.

Logstash can be introduced later if the project requires more advanced log parsing, transformation or routing.

3. Why Elastic Agent Was Selected

Elastic Agent was selected as the endpoint data collection solution because it supports collecting Windows event logs and forwarding them directly to Elasticsearch.

It provides a centralized approach to collecting endpoint telemetry without requiring a separate Logstash instance.

This makes it suitable for the project's initial requirements, which involve monitoring Windows activity and analysing security events through the Elastic Stack.


