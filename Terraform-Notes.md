
service control policies controlling action over IAM


```
aws acm import-certificate --certificate fileb://train-dev.cisalearning.org.crt --private-key fileb://train-dev.cisalearning.org.key --certificate-chain fileb://ca.crt
{
    "CertificateArn": "arn:aws-us-gov:acm:us-gov-east-1:011334028644:certificate/943fa91f-1f92-493b-a4bd-82f28a29b5d3"
}
```


* https://github.com/terraform-aws-modules/terraform-aws-vpn-gateway
* https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/client-authentication.html#mutual
* https://docs.aws.amazon.com/vpn/index.html
* https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-getting-started.html
* https://www.terraform.io/docs/cli/commands/import.html
* https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/organizations_organizational_units
* https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organizational_unit