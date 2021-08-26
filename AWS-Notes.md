

* employ a management vpc per aws well architected framework
* keeping the ATO in mind, it would be through AWS Organizations with a Mgmt acct, Prod acct, Dev acct, etc

* You can use organizational units (OUs) to group accounts together to administer as a single unit
* azure equivalent to organizational units
* * Organizational units (OUs) in an Active Directory Domain Services (AD DS) managed domain let you logically group objects such as user accounts, service accounts, or computer accounts. ... AADDC Users - includes users and groups synchronized in from the Azure AD tenant
* aws equivalent of azure subscriptions
* * Azure subscriptions are a grouping of resources with an assigned owner responsible for billing and permissions management. Unlike AWS, where any resources created under the AWS account are tied to that account, subscriptions exist independently of their owner accounts, and can be reassigned to new owners as needed
* aws equivalent of azure resource groups
* * Azure resource groups are not directly comparable to AWS resource groups. While AWS allows a resource to be tagged into multiple resource groups, an Azure resource is always associated with one resource group


`openssl pkcs12 -in client1.train-dev.cisalearning.org.crt -inkey client1.train-dev.cisalearning.org.key -export -out client1.train.pfx`
* https://serverfault.com/questions/1043158/i-want-to-combine-my-rsa-public-with-my-rsa-private-to-a-pfx-that-i-can-use-to

* https://docs.microsoft.com/en-us/azure/architecture/aws-professional/services
* https://stackoverflow.com/questions/59959363/terraform-template-for-aws-route-table
* https://github.com/jetbrains-infra/terraform-aws-vpc-with-private-subnets-and-nat/blob/master/security_group.tf
* https://github.com/terraform-google-modules/terraform-google-network/blob/v3.4.0/modules/network-peering/main.tf
* https://github.com/grem11n/terraform-aws-vpc-peering
* https://github.com/cloudposse/terraform-aws-vpc-peering
* https://konekti.us/post/simple-vpc-peering-with-terraform/
* https://stackoverflow.com/questions/49743220/how-do-i-create-a-ssh-key-in-terraform-aws
* https://discuss.hashicorp.com/t/vpc-peering-not-working-when-using-provider-with-assume-role-in-aws-credentials-file/1586
* https://github.com/terraform-aws-modules/terraform-aws-alb/blob/v6.5.0/examples/complete-alb/main.tf
* https://medium.com/cognitoiq/terraform-and-aws-application-load-balancers-62a6f8592bcf
* https://github.com/kunduso/aws-vpc-peering-using-terraform