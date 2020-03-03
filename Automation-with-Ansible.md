commands used to install ansible on your controller
   sudo apt-add-repository ppa:ansible/ansible
   sudo apt-get update
   sudo apt-get install sshpass ansible -y
   sudo apt-get install python-pip python-setuptools -y
   sudo pip install wheel pywinrm pywinrm[kerberos]
   vi inventory.txt

prepare windows for automation
 wget pull ansible.ps1
 unblock-file .\asible.ps1
 .\ansible.ps1
 append to inventory.txt 
 [windows:vars]
 ansible_user= user
 ansible_port= 5986
 ansible_connection=winrm
 ansible_winrm_server_cert_validation=ignore
 ansible_winrm_transport=ntlm