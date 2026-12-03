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

# 3. Elasticsearch Installation

### Environment
- Operating System: Ubuntu Server
- Component: Elasticsearch

### Verification

After installation, I verified that Elasticsearch was running using: **sudo systemctl status elasticsearch**

The service returned an active (running) status, confirming that Elasticsearch was running successfully.

I then tested its API endpoint using:  **curl -k -u elastic https://localhost:9200** 

Elasticsearch returned a JSON response containing cluster information, node details and version information.

### Evidence
<img width="1322" height="387" alt="Elastic search installation" src="https://github.com/user-attachments/assets/7e93cf2d-fa9c-4841-b974-44244a26b815" />

<img width="736" height="335" alt="Elastic-search response api" src="https://github.com/user-attachments/assets/1f80e894-14c8-46df-a53a-d0f18c6de85e" />

# 4. Kibana Installation and Configuration

## Installation

Kibana 9.5.7 was installed on the Ubuntu Server VM to provide a web-based interface for interacting with Elasticsearch.
The service status was verified using: **sudo systemctl status kibana**
The service returned an active(running) status

## Remote Access Configuration

Kibana was configured to listen on a network interface accessible to other machines on the lab network.
This allowed the Kibana web interface to be accessed from the Windows VM through a web browser.

## Elasticsearch Connection and Security

Kibana was configured to communicate with Elasticsearch over HTTPS. The Elasticsearch HTTP CA certificate (http_ca.crt) was copied into Kibana's configuration directory, with appropriate permissions granted to the Kibana service account. This enabled Kibana to verify Elasticsearch's HTTPS certificate.

## Verification
Successfully accessed the Kibana web interface from the Windows VM and logged in.
<img width="1916" height="920" alt="kibana welcome" src="https://github.com/user-attachments/assets/b32db9f1-160e-46da-acd8-71052d12fc36" />

