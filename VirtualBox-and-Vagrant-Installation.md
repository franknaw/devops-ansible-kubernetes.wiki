### Install VirtualBox RH 8

* Download repo file.
* `wget https://download.virtualbox.org/virtualbox/rpm/el/virtualbox.repo`
* `sudo mv virtualbox.repo /etc/yum.repos.d/`
* Import Oracle key `wget -q https://www.virtualbox.org/download/oracle_vbox.asc`
* `sudo rpm --import oracle_vbox.asc`
* Add EPEL Repo, if not already 
* `sudo dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm`
* Install required build tools 
* `sudo dnf -y install binutils kernel-devel kernel-headers libgomp`
* `make patch gcc glibc-headers glibc-devel dkms`












***
### References
* https://computingforgeeks.com/how-to-install-virtualbox-on-centos-rhel-8/

