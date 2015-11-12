**Ansible-vcloud** is a set of [ansible](http://docs.ansible.com/) playbooks for automated installation and administration of "Multi-omics Research Environment" on a cloud platform.

![Components of Multi-omics Research Environment ](https://github.com/olgamelnichuk/ansible-vcloud/blob/master/images/MORE_components.png)

Components ready for installation with ansible scripts:
* Local DNS - local name server
* LDAP - user's account database
* NFS - in-cloud data sharing solution
* [Docker] (https://www.docker.com/) Cluster - solution to run dockerized analysis pipelines
* [Docker Registry] (https://docs.docker.com/registry/) - private docker registry server
* [MediaWiki] (https://www.mediawiki.org/wiki/MediaWiki) - user's wiki pages
* Playground VM - user's playground VM
* [iRODS] (http://irods.org/) - main data storage and data sharing solution

Components ready for installation with ansible scripts:
{|
!Component
!Ansible playbook
!Description
|-
|Local DNS - local name server
|$ ansible-playbook -c ssh -i hosts dns.yml -e@./my/emif_vars.yml --tags dns_master
|
|-
|LDAP - users accounts
|$ ansible-playbook -c ssh -i hosts ldap.yml -e@./my/emif_vars.yml --tags ldap_server
|
|-
|NFS - in-cloud data sharing solution
|$ ansible-playbook -c ssh -i hosts nfs.yml -e@./my/emif_vars.yml
|
|-
|[Docker] (https://www.docker.com/) Cluster - solution to run dockerized analysis pipelines
|$ ansible-playbook -c ssh -i hosts docker_openlava.yml -e@./my/emif_vars.yml
|
|-
|[Docker Registry] (https://docs.docker.com/registry/) - private docker registry server
|$ ansible-playbook -c ssh -i hosts docker_registry.yml -e@./my/emif_vars.yml
|
|-
|[MediaWiki] (https://www.mediawiki.org/wiki/MediaWiki) - user's wiki pages
|$ ansible-playbook -c ssh -i hosts mediawiki.yml -e@./my/emif_vars.yml
|
|-
|Playground VM - user's playground VM
|$ ansible-playbook -c ssh -i hosts playground_vm.yml -e@./my/emif_vars.yml
|
|-
|[iRODS] (http://irods.org/) - main data storage and data sharing solution
| See description - installation of iRODS consists of three components and three appropriate playbooks
|
|} 