


```
aws acm import-certificate --certificate fileb://server.crt --private-key fileb://server.key --certificate-chain fileb://ca.crt
{
    "CertificateArn": "arn:aws-us-gov:acm:us-gov-east-1:011334028644:certificate/0767ba0a-933c-465a-b34a-888d2249791a"
}
```



* https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/client-authentication.html#mutual
* https://docs.aws.amazon.com/vpn/index.html
* https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-getting-started.html
* https://www.terraform.io/docs/cli/commands/import.html
* https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/organizations_organizational_units
* https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organizational_unit