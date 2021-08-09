#### Azure Container CLI
* az container list --resource-group Development --subscription Development
```
[
  {
    "containers": [
      {
        "command": null,
        "environmentVariables": [
          {
            "name": "MOODLE_DOCKER_DB",
            "secureValue": null,
            "value": "'pgsql'"
          }
        ],
        "image": "lmscontainerregistry6.azurecr.io/moodle-app:v1.3",
        "instanceView": null,
        "livenessProbe": null,
        "name": "lmscontainer",
        "ports": [
          {
            "port": 80,
            "protocol": "TCP"
          },
          {
            "port": 443,
            "protocol": "TCP"
          }
        ],
        "readinessProbe": null,
        "resources": {
          "limits": null,
          "requests": {
            "cpu": 2.0,
            "gpu": null,
            "memoryInGb": 8.0
          }
        },
        "volumeMounts": null
      }
    ],
    "diagnostics": null,
    "dnsConfig": null,
    "id": "/subscriptions/b0f019f4-10cd-4344-a744-db53ca2b95e9/resourceGroups/Development/providers/Microsoft.ContainerInstance/containerGroups/lmscontainer",
    "identity": null,
    "imageRegistryCredentials": [
      {
        "password": null,
        "server": "lmscontainerregistry6.azurecr.io",
        "username": "lmscontainerregistry6"
      }
    ],
    "instanceView": null,
    "ipAddress": {
      "dnsNameLabel": null,
      "fqdn": null,
      "ip": "172.16.6.4",
      "ports": [
        {
          "port": 80,
          "protocol": "TCP"
        },
        {
          "port": 443,
          "protocol": "TCP"
        }
      ],
      "type": "Private"
    },
    "location": "eastus",
    "name": "lmscontainer",
    "networkProfile": {
      "id": "/subscriptions/b0f019f4-10cd-4344-a744-db53ca2b95e9/resourceGroups/Development/providers/Microsoft.Network/networkProfiles/lmscontainer-networkProfile",
      "resourceGroup": "Development"
    },
    "osType": "Linux",
    "provisioningState": "Succeeded",
    "resourceGroup": "Development",
    "restartPolicy": "OnFailure",
    "tags": {},
    "type": "Microsoft.ContainerInstance/containerGroups",
    "volumes": null
  }
]
```

*  Test-NetConnection -ComputerName 172.16.6.4 -InformationLevel Detailed
```
ComputerName           : 172.16.6.4
RemoteAddress          : 172.16.6.4
NameResolutionResults  : 172.16.6.4
InterfaceAlias         : Hub
SourceAddress          : 10.10.0.2
NetRoute (NextHop)     : 0.0.0.0
PingSucceeded          : True
PingReplyDetails (RTT) : 8 ms
```

#### Azure VNet Peering
* Setup peering from Hub Vnet to LMS Vnet
* Selected "Use this virtual networks gateway or route server"
* Setup peering from LMS Vnet to Hub Vnet
* Selected "Use the remote virtual networks gateway or route service"

#### Azure Route Tables
* Virtual network peering is a non-transitive relationship between two virtual networks.  
* In Azure "peer-to-peer transitive routing describes network traffic between two virtual networks that are routed through an intermediate virtual network with a router
* For example VNet1 has peered with the VNet2 network, and VNet2 has peered with VNet3, but VNet1 and VNet3 are not connected.  For network traffic to get from VNat1 to VNet3, it would have to go through the VNet2 network.  This action is known as transitive routing.

#### Testing Network Connectivity via powershell
* Test-NetConnection -ComputerName 172.16.4.4 -InformationLevel Detailed -DiagnoseRouting
* Test-NetConnection -ComputerName 172.16.4.4 -InformationLevel Detailed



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


* https://scrafto.medium.com/connecting-to-azure-vpn-from-mac-19e275facb20
* https://blog.nigelsim.org/2019-09-21-azure-point-to-site-vpn-on-linux/
* https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal.md
* https://docs.microsoft.com/en-us/azure/storage/files/storage-files-configure-p2s-vpn-linux
* https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-openvpn-clients
* https://serverfault.com/questions/840920/how-connect-a-linux-box-to-an-azure-point-to-site-gateway
* https://blog.andreev.it/?p=3889
* https://docs.microsoft.com/en-us/azure/storage/files/storage-files-configure-p2s-vpn-linux
* https://serverfault.com/questions/840920/how-connect-a-linux-box-to-an-azure-point-to-site-gateway
* https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/vpn-gateway/vpn-gateway-certificates-point-to-site-linux.md
* https://github.com/MicrosoftDocs/azure-docs/blob/master/articles/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal.md
* https://blog.nigelsim.org/2019-09-21-azure-point-to-site-vpn-on-linux/
* https://wiki.cac.washington.edu/display/infra/Extracting+Certificate+and+Private+Key+Files+from+a+.pfx+File
* https://charbelnemnom.com/use-azure-vpn-gateway-to-route-traffic-between-spoke-networks/
* https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-rm-ps





