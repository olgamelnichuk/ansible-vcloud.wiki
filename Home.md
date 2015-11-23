**Ansible-vcloud** is a set of [ansible](http://docs.ansible.com/) playbooks for automated installation and administration of "Multi-omics Research Environment" on a cloud platform.

![Components of Multi-omics Research Environment ](https://github.com/olgamelnichuk/ansible-vcloud/blob/master/images/MORE_components.png)

Before you start running ansible playbooks be sure:
 * you've installed latest version of [ansible] (http://docs.ansible.com/ansible/intro_installation.html)
 * you have up-to-date [inventory file] (https://github.com/olgamelnichuk/ansible-vcloud/wiki/Home/#inventory-file)
 * you have up-to-date [config file] (https://github.com/olgamelnichuk/ansible-vcloud/wiki/Home/#configuration-file)
 * you have [ssh keys] (https://github.com/olgamelnichuk/ansible-vcloud/wiki/Home/#ssh-keys) installed to access required VMs

Components that ready for installation with ansible playbooks:

Component | Ansible playbook 
---|------
Local DNS - local name server|`$ ansible-playbook -c ssh -i hosts dns.yml -e@./my/project_vars.yml --tags dns_master`
LDAP - user's account database|`$ ansible-playbook -c ssh -i hosts ldap.yml -e@./my/project_vars.yml --tags ldap_server`
NFS - in-cloud data sharing solution|`$ ansible-playbook -c ssh -i hosts nfs.yml -e@./my/project_vars.yml`
[Docker] (https://www.docker.com/) Cluster - solution to run dockerized analysis pipelines|`$ ansible-playbook -c ssh -i hosts docker_openlava.yml -e@./my/project_vars.yml`
[Docker Registry] (https://docs.docker.com/registry/) - private docker registry server|`$ ansible-playbook -c ssh -i hosts docker_registry.yml -e@./my/project_vars.yml`
[MediaWiki] (https://www.mediawiki.org/wiki/MediaWiki) - user's wiki pages|`$ ansible-playbook -c ssh -i hosts mediawiki.yml -e@./my/project_vars.yml`
Playground VM - user's playground VM|`$ ansible-playbook -c ssh -i hosts playground_vm.yml -e@./my/project_vars.yml`
[iRODS] (http://irods.org/) - data sharing solution|
iRODS-iCAT|`$ ansible-playbook -c ssh -i hosts irods.yml -e@./my/emif_vars.yml --tags irods_icat`
iRODS DB|`$ ansible-playbook -c ssh -i hosts irods.yml -e@./my/emif_vars.yml --tags irods_db`
iRODS pull all together|`$ ansible-playbook -c ssh -i hosts irods.yml -e@./my/emif_vars.yml --tags irods_resctree`
tranSMART|`$ ansible-playbook -c ssh -i hosts transmart.yml -e@./my/emif_vars.yml --tags transmart_source`

### Inventory file
Inventory file contains IP addresses of VMs and component assignments.
Create your own inventory file from the template hosts_tmpl in the root of the project. The inventory  file can be stored in the project root or whatever folder you like, just be sure you remember the path as you'll need to specify it in every ansible playbook command.

Here is an example of hosts file:

```
[local]
localhost

[bastion]
bastion

[irods_db]
141.??.??.45 ansible_ssh_user=ansible

[irods_icat]
141.??.??.46 ansible_ssh_user=ansible

[irods_resource]
141.??.??.47 ansible_ssh_user=ansible
#141.??.??.48 ansible_ssh_user=ansible
...
```

**N.B.** Here and further we assumed that internal VMs address looks like 141.??.??.??. Please don't forget to change it appropriately to your cloud local IP addresses. 
 
The word in square brackets is the name of the hosts group. By specifying a group in a playbook you are telling ansible to run a playbook on all hosts from this group. You can always use '#' symbol to comment out hosts you do not need right now (e.g. when debugging).

Specifying ansible_ssh_user for the host you are telling ansible to use this user in ssh connection, otherwise your current username is used. In this project default user is ansible and it is used to install software on VMs. This user is created automatically on a VM when you set up ssh keys for it. It has root privileges and you can do sudo without entering root password.

### Configuration file
Configuration file contains all specific settings for the Multi-omics Reserach Environment. Create your own configuration file from the template project_vars.yml in the root of the project. You can download template and put it into an easy-to-reach directory, e.g. \<project-root\>/my/project_vars.yml so when running the playbooks the command will look like:

`$ ansible-playbook -c ssh -i hosts playbook.yml -e@./my/project_vars.yml`

### SSH keys
Add your bastion's IP address and port into SSH config
```
Host bastion
    HostName <bastion's IP address>
    Port <bastion's port>

Host 141.??.*
    ProxyCommand ssh -A ansible@bastion -W %h:%p
```
To setup ssh key for bastion run following command (be sure you know root password for the bastion):

`$ ansible-playbook -c ssh -i hosts setup_ssh_key.yml --extra-vars="hosts=bastion key_tag=bastion" --ask-pass`

When the key for the bastion successfully created and installed you can do the same for the internal machine, e.g. 141.??.??.45:

`$ ansible-playbook -c ssh -i hosts setup_ssh_key.yml --extra-vars="hosts=141.??.??.45 key_tag=vm" --ask-pass`

