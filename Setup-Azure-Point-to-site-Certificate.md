### Azure Point-to-site Certificate Configuration

This document shows how to setup root and client certificates for connecting to an Azure VPN.  The actual setting up of the "Virtual Network Gateway" will be outlined in a later document.  This document will show how to generate both root and client certificates and connect from Windows, Mac and Linux clients.

#### Using Windows Power Shell to generate a self-signed Root and Client certificate.
* Generate self-signed root certificate
```
$cert = New-SelfSignedCertificate -Type Custom -KeySpec Signature `
-Subject "CN=P2SVPNRootCert" -KeyExportPolicy Exportable `
-HashAlgorithm sha256 -KeyLength 2048 `
-CertStoreLocation "Cert:\CurrentUser\My" -KeyUsageProperty Sign -KeyUsage CertSign
```
* Generate the client certificate using the `$cert` variable defined above.
```
New-SelfSignedCertificate -Type Custom -DnsName P2SChildCertRR -KeySpec Signature `
-Subject "CN=P2SVPNClientCert" -KeyExportPolicy Exportable `
-HashAlgorithm sha256 -KeyLength 2048 `
-CertStoreLocation "Cert:\CurrentUser\My" `
-Signer $cert -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2")
```
* To list certificates located in `Current User/Personal`
```
Get-ChildItem -Path "Cert:\CurrentUser\My"
Results:
Thumbprint                                Subject
----------                                -------
92E2A4C70B935DB6261641D8FF1576E05AC11E96  CN=P2SVPNRootCert
FAF0135710B41E27C4FAEFF81DD3C6E15F2812A3  CN=P2SVPNClientCert
```
* This will return the certificates thumbprint which then can be used to retrieve an imported certificate into a variable for generating a client certificate if needed.
```
$cert = Get-ChildItem -Path "Cert:\CurrentUser\My\92E2A4C70B935DB6261641D8FF1576E05AC11E96"
```


#### Using OpenSSL to generate a self-signed Root and Client certificate.


#### Configuring Point-to-Site Root Certificate

#### Connecting to the Azure VPN from Windows

#### Connecting to the Azure VPN from Linux

#### Connecting to the Azure VPN from MAC
  

#### References: 
* https://docs.microsoft.com/en-us/azure/vpn-gateway/point-to-site-vpn-client-configuration-azure-cert#linuxinstallcli
* https://docs.microsoft.com/en-us/azure/vpn-gateway/point-to-site-how-to-vpn-client-install-azure-cert
* https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site
* https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-certificates-point-to-site-linux
* https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-point-to-site-resource-manager-portal

