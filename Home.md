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