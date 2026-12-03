# 1. Elasticsearch Installation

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

# 2. Kibana Installation and Configuration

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
