# Wazuh Agent Installation

This is Wazuh security platform that provides unified XDR and SIEM protection for endpoints and cloud workloads. The solution is composed of the Wazuh agent and three central components: the Wazuh server, the Wazuh indexer, and the Wazuh dashboard.

## Prerequisites:
1. Wazuh Manager and Dashboard are already deployed in a single server and running perfectly this project deals with 
managing the Wazuh agent installation in multiple servers to be enrolled in a single master Wazuh Manager.
Related Documentation to refer: https://documentation.wazuh.com/current/installation-guide/index.html

## Information about playbook's in this project:

1. **Wazuh_agent_Installation_playbook.yml** - Playbook that first detects the OS distribution 
and version such as (CentOS/AlmaLinux/Rocky/Debian/Ubuntu) and 
depending upon the OS distribution and version install Wazuh agent with required 
dependency and commands.

2. **wazuh_hosts.yml** - Contains the list of hosts to which the agents are required to be deployed,
this file is also grouped in sub-parts or childrens which help the user to keep a clean and well
organized inventory file.
