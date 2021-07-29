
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

#### Azure Storage - Setup via CLI
```
[tnaw@sublevel ~]$ az group create --name migration --location "East US"
{
  "id": "/subscriptions/b0f019f4-10cd-4344-a744-db53ca2b95e9/resourceGroups/migration",
  "location": "eastus",
  "managedBy": null,
  "name": "migration",
  "properties": {
    "provisioningState": "Succeeded"
  },
  "tags": null,
  "type": "Microsoft.Resources/resourceGroups"
}

```

```
az storage account create \
    --name vhdsuploads \
    --resource-group migration \
    --location "East US" \
    --sku Standard_ZRS \
    --encryption-services blob

{
  "accessTier": "Hot",
  "allowBlobPublicAccess": null,
  "allowCrossTenantReplication": null,
  "allowSharedKeyAccess": null,
  "azureFilesIdentityBasedAuthentication": null,
  "blobRestoreStatus": null,
  "creationTime": "2021-07-29T16:37:38.938008+00:00",
  "customDomain": null,
  "enableHttpsTrafficOnly": true,
  "enableNfsV3": null,
  "encryption": {
    "encryptionIdentity": null,
    "keySource": "Microsoft.Storage",
    "keyVaultProperties": null,
    "requireInfrastructureEncryption": null,
    "services": {
      "blob": {
        "enabled": true,
        "keyType": "Account",
        "lastEnabledTime": "2021-07-29T16:37:39.094225+00:00"
      },
      "file": {
        "enabled": true,
        "keyType": "Account",
        "lastEnabledTime": "2021-07-29T16:37:39.094225+00:00"
      },
      "queue": null,
      "table": null
    }
  },
  "extendedLocation": null,
  "failoverInProgress": null,
  "geoReplicationStats": null,
  "id": "/subscriptions/b0f019f4-10cd-4344-a744-db53ca2b95e9/resourceGroups/migration/providers/Microsoft.Storage/storageAccounts/vhdsuploads",
  "identity": null,
  "isHnsEnabled": null,
  "keyCreationTime": {
    "key1": "2021-07-29T16:37:39.094225+00:00",
    "key2": "2021-07-29T16:37:39.094225+00:00"
  },
  "keyPolicy": null,
  "kind": "StorageV2",
  "largeFileSharesState": null,
  "lastGeoFailoverTime": null,
  "location": "eastus",
  "minimumTlsVersion": null,
  "name": "vhdsuploads",
  "networkRuleSet": {
    "bypass": "AzureServices",
    "defaultAction": "Allow",
    "ipRules": [],
    "resourceAccessRules": null,
    "virtualNetworkRules": []
  },
  "primaryEndpoints": {
    "blob": "https://vhdsuploads.blob.core.windows.net/",
    "dfs": "https://vhdsuploads.dfs.core.windows.net/",
    "file": "https://vhdsuploads.file.core.windows.net/",
    "internetEndpoints": null,
    "microsoftEndpoints": null,
    "queue": "https://vhdsuploads.queue.core.windows.net/",
    "table": "https://vhdsuploads.table.core.windows.net/",
    "web": "https://vhdsuploads.z13.web.core.windows.net/"
  },
  "primaryLocation": "eastus",
  "privateEndpointConnections": [],
  "provisioningState": "Succeeded",
  "resourceGroup": "migration",
  "routingPreference": null,
  "sasPolicy": null,
  "secondaryEndpoints": null,
  "secondaryLocation": null,
  "sku": {
    "name": "Standard_ZRS",
    "tier": "Standard"
  },
  "statusOfPrimary": "available",
  "statusOfSecondary": null,
  "tags": {},
  "type": "Microsoft.Storage/storageAccounts"
}

```

```
az ad signed-in-user show --query objectId -o tsv | az role assignment create \
    --role "Storage Blob Data Contributor" \
    --assignee @- \
    --scope "/subscriptions/Development/resourceGroups/migration/providers/Microsoft.Storage/storageAccounts/vhduploads"

az storage container create \
    --account-name <storage-account> \
    --name <container> \
    --auth-mode login
```

***


#### Install Terraform
* sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
* sudo dnf repolist
```
hashicorp                                                               Hashicorp Stable - x86_64
```


