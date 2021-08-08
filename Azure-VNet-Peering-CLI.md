### Azure VNet Peering CLI

```
az network vnet peering create \
  --subscription "Network Hub" \
  --resource-group "DMZ" \
  --vnet-name "Hub_LMS_Staging" \
  --allow-gateway-transit true \
  --remote-vnet "LMS" \
  --use-remote-gateways true


``` 









***
#### Notes
* Setup peering from Hub Vnet to LMS Vnet
* Selected "Use this virtual networks gateway or route server"
* Setup peering from LMS Vnet to Hub Vnet
* Selected "Use the remote virtual networks gateway or route service"