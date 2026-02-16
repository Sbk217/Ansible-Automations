# Ansible-Automations
Ansible automation projects which can be utilized in on-premise or cloud environments for automating various tasks

Prerequisites:

You need to have a Master Linux Server from which you can orchestrate the ansible automations.

1. In the master server install ansible
2. Create a ansible_bot user in the master server
3. Create a ssh (ed-25519) key pair for the ansible_bot user
4. Create ansible_bot user to all the remote servers with which you want the ansible_bot user perform the ansible automations.
4. Copy and paste the public SSH key generated in the master node server to all the remote servers within the /home/ansible_bot/.ssh/authorized_keys file.
5. Give ansible_bot user sudo privileges in the remote servers.
6. Test the ansible_bot user ssh connection to all the remote servers.
7. Clone this repository to the master node server in the /home/ansible_bot/ansible-automation/ directory.
8. Check the required ansible mini project readme files for more details.
