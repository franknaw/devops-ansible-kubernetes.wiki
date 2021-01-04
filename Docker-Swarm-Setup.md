#### Prerequisites
* https://github.com/franknaw/devops-docker-swarm-ansible/wiki/Ansible-Installation-and-Examples
* https://github.com/franknaw/devops-docker-swarm-ansible/wiki/VirtualBox-and-Vagrant-Installation

***

### Docker Swarm
* Create shared folders that will be used as volumes 
```
mkdir /data
mkdir /data/db-01 /data/db-02 /data/db-03
mkdir /data/config-01 /data/config-02 /data/config-03
chmod 666 /data/db-* /data/config-*
```
### TODO Finish


***
### References
* https://medium.com/@gjovanov/mongo-docker-swarm-fully-automated-cluster-9d42cddcaaf5