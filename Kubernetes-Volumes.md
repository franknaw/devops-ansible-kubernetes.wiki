### Start with NFS.

* Create NFS server on host machine (RH8)
  * `sudo dnf install nfs-utils`
  * `sudo systemctl enable --now nfs-server`
  * `sudo cat /proc/fs/nfsd/versions`
  * `sudo mount --bind /var/data /srv/nfs4/data`
  * `sudo showmount -e`
  * `/srv/nfs4/data 192.168.1.0/24`
  * `sudo vi /etc/fstab`
  * Add `/var/data	/srv/nfs4/data	 none   bind   0   0`
  * `sudo vi /etc/exports`
  * Add `/srv/nfs4/data         192.168.1.0/24(rw,sync,no_subtree_check,crossmnt,fsid=0)`
  * `sudo exportfs -ra`
  * Add rules below
```
  firewall-cmd --zone=public --add-port=2049/tcp --permanent
  firewall-cmd --zone=public --add-port=2049/udp --permanent
  firewall-cmd --zone=public --add-port=37513/udp --permanent
  firewall-cmd --zone=public --add-port=37513/tcp --permanent
  firewall-cmd --zone=public --add-port=111/tcp --permanent
  firewall-cmd --zone=public --add-port=111/udp --permanent
  firewall-cmd --reload
```
* On kubernetes master
  * To note: vagrant config needs to have public network on same subnet as NFS server.  See [Vagrant File](https://github.com/franknaw/devops-ansible-kubernetes/blob/master/kubernetes/Vagrantfile).
  * `showmount 192.168.1.160`
```
Hosts on 192.168.1.160:
192.168.1.10
```
  * `sudo mkdir /data`
  * `sudo mount -t nfs 192.168.1.160:/srv/nfs4/data /data`
* Cleanup if desired
  * `sudo umount -l /data`

***

### Create an NFS persistence volume storage class
* Create PersistentVolume
```
cat > nfs.yaml << EOF
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
  labels:
    name: mynfs # name can be anything
spec:
  storageClassName: manual # same storage class as pvc
  capacity:
    storage: 2Gi
  accessModes:
    - ReadWriteMany
  nfs:
    server: 192.168.1.160 # ip addres of nfs server
    path: "/srv/nfs4/data" # path to directory
EOF
```
* `kubectl apply -f nfs.yaml`



***
### References
* https://linuxize.com/post/how-to-install-and-configure-an-nfs-server-on-centos-8/
* https://www.golinuxcloud.com/configure-nfs-server-client-rhel-centos-7-8/
* https://computingforgeeks.com/install-and-configure-nfs-server-on-centos-rhel/
* https://computingforgeeks.com/configure-nfs-client-on-centos-rhel/
* https://medium.com/@myte/kubernetes-nfs-and-dynamic-nfs-provisioning-97e2afb8b4a9

