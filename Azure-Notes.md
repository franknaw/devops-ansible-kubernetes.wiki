
#### Install CLI CentOS 8
* sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
```
sudo sh -c 'echo -e "[azure-cli]
name=Azure CLI
baseurl=https://packages.microsoft.com/yumrepos/azure-cli
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/azure-cli.repo'
```
* sudo yum install azure-cli
* To skip browser
* * az login --use-device-code

***
#### zoom work
* xdg-mime default Zoom.desktop x-scheme-handler/zoommtg
* xdg-mime query default x-scheme-handler/zoommtg
* xdg-settings get default-url-scheme-handler zoommtg
* xdg-settings set default-url-scheme-handler zoommtg Zoom.desktop
* https://www.pclinuxos.com/forum/index.php?topic=151932.0
* https://man.archlinux.org/man/xdg-settings.1

***

#### Install Terraform
* sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
* sudo dnf repolist
```
hashicorp                                                               Hashicorp Stable - x86_64
```


