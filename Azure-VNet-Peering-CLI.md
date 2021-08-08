### Azure VNet Peering CLI

```
az network vnet peering create \
  --subscription \
  --resource-group \
  --vnet-name \
  --remote-vnet \
  --allow-forwarded-traffic \
  --allow-gateway-transit \
  --allow-vnet-access \
  --use-remote-gateways 

``` 









***
#### Notes
* Setup peering from Hub Vnet to LMS Vnet
* Selected "Use this virtual networks gateway or route server"
* Setup peering from LMS Vnet to Hub Vnet
* Selected "Use the remote virtual networks gateway or route service"