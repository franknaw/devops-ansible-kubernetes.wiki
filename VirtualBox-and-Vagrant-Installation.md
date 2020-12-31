### Install VirtualBox RH 8

* Download repo file.
* `wget https://download.virtualbox.org/virtualbox/rpm/el/virtualbox.repo`
* `sudo mv virtualbox.repo /etc/yum.repos.d/`
* Import Oracle key `wget -q https://www.virtualbox.org/download/oracle_vbox.asc`
* `sudo rpm --import oracle_vbox.asc`
* Add EPEL Repo, if not already 
* `sudo dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm`
* Install required build tools 
* `sudo dnf -y install binutils kernel-devel kernel-headers libgomp make patch gcc glibc-headers glibc-devel dkms`
* Install VirtualBox 6.1
* `sudo dnf install -y VirtualBox-6.1`
* Add `vboxusers` group to current user
* `sudo usermod -aG vboxusers $USER`
* Rebuild Kernel modules
* `sudo /usr/lib/virtualbox/vboxdrv.sh setup`
* To start VBox from command line
* `VirtualBox`
* Download and install extension pack - open in file browser and click the binary to install
* `wget https://download.virtualbox.org/virtualbox/6.1.6/Oracle_VM_VirtualBox_Extension_Pack-6.1.6.vbox-extpack`














***
### References
* https://computingforgeeks.com/how-to-install-virtualbox-on-centos-rhel-8/

