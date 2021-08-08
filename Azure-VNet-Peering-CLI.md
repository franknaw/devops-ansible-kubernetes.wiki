### Azure VNet Peering CLI

```
az network vnet peering create \
  --subscription "Network Hub" \
  --resource-group "DMZ" \
  --name "Hub_LMS_Staging" \
  --vnet-name "Hub" \
  --allow-gateway-transit \
  --remote-vnet "LMS" \
  --use-remote-gateways \
  --allow-vnet-access \
  --allow-forwarded-traffic


az network vnet peering create \
  --subscription "Network Hub" \
  --resource-group "DMZ" \
  --name "Hub_LMS_Staging" \
  --vnet-name "Hub" \
  --allow-gateway-transit \
  --remote-vnet "LMS" \
  --allow-vnet-access \
  --allow-forwarded-traffic

``` 









***
#### Notes
* Setup peering from Hub Vnet to LMS Vnet
* Selected "Use this virtual networks gateway or route server"
* Setup peering from LMS Vnet to Hub Vnet
* Selected "Use the remote virtual networks gateway or route service"