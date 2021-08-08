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



az network vnet peering create \
  --subscription "Development" \
  --resource-group "Development" \
  --name "Hub_LMS_Staging" \
  --vnet-name "Hub" \
  --allow-gateway-transit \
  --remote-vnet "LMS" \
  --allow-vnet-access \
  --allow-forwarded-traffic


az network vnet peering create -g DMZ -n Hub_LMS_Development --vnet-name 7b1c8b61-3126-4a09-bd1f-75a324f05bde \
    --remote-vnet b0f019f4-10cd-4344-a744-db53ca2b95e9 --allow-vnet-access --allow-gateway-transit 

Subscription id DMZ
7b1c8b61-3126-4a09-bd1f-75a324f05bde

HUB
113fafc3-5f66-4595-b18d-8affc1ae7618


Sub it lms
b0f019f4-10cd-4344-a744-db53ca2b95e9

lms 
114925b7-9b58-47f2-891e-de2b7c39d0bc

``` 









***
#### Notes
* Setup peering from Hub Vnet to LMS Vnet
* Selected "Use this virtual networks gateway or route server"
* Setup peering from LMS Vnet to Hub Vnet
* Selected "Use the remote virtual networks gateway or route service"