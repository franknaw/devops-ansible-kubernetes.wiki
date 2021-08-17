



#### Create EBS

```
aws ec2 create-volume \
--availability-zone "us-gov-east-1a" \
--no-encrypted \
--volume-type "gp2" \
--size 80 \
--no-multi-attach-enabled \

{
    "AvailabilityZone": "us-gov-east-1a",
    "CreateTime": "2021-08-17T13:12:02.000Z",
    "Encrypted": false,
    "Size": 80,
    "SnapshotId": "",
    "State": "creating",
    "VolumeId": "vol-0af1da521c8a4d7c2",
    "Iops": 240,
    "Tags": [],
    "VolumeType": "gp2",
    "MultiAttachEnabled": false
}

aws ec2 create-tags \
    --resources vol-0af1da521c8a4d7c2 --tags Key=Name,Value=vhd
```

```
aws ec2 describe-volumes --volume-ids vol-0af1da521c8a4d7c2
{
    "Volumes": [
        {
            "Attachments": [],
            "AvailabilityZone": "us-gov-east-1a",
            "CreateTime": "2021-08-17T13:12:02.129Z",
            "Encrypted": false,
            "Size": 80,
            "SnapshotId": "",
            "State": "available",
            "VolumeId": "vol-0af1da521c8a4d7c2",
            "Iops": 240,
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "vhd"
                }
            ],
            "VolumeType": "gp2",
            "MultiAttachEnabled": false
        }
    ]
}
```


#### Create EC2 
```
aws ec2 create-instance

```


* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html
* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-volume.html
* https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ebs/index.html#cli-aws-ebs
* https://docs.aws.amazon.com/cli/latest/reference/ec2/create-tags.html

#### Update AWS CLI.
* `aws --version`
```
ws-cli/1.16.253 Python/3.6.8 Linux/4.18.0-305.10.2.el8_4.x86_64 botocore/1.12.243
```
* `pip3 install awscli --upgrade --user`
* `aws --version`
```
aws-cli/1.20.22 Python/3.6.8 Linux/4.18.0-305.10.2.el8_4.x86_64 botocore/1.21.22
```

* https://linuxconfig.org/install-aws-cli-on-redhat-8


#### VPCs

* Dev
* * dev-secure 10.7.0.0/16
* * * Subnet dev-secure-a 10.7.1.0/14
* * * EC2 dev-edge public 18.253.125.188 private 10.7.1.188
* * * Subnet dev-secure-b 10.7.2.0/14
* * * Subnet dev-secure-c 10.7.3.0/14
* * dev-app 10.8.0.0/16
* * * Subnet dev-app-a 10.8.1.0/14
* * * Subnet dev-app-b 10.8.2.0/14
* * * Subnet dev-app-c 10.8.3.0/14
* * dev-web 10.9.0.0/16
* * * Subnet dev-web-a 10.9.1.0/14
* * * EC2 dev-web-moodle public 18.252.64.88 private 10.9.1.223
* * * EC2 html public 18.253.203.154 private 10.9.1.78
* * * EC2 stage-edge public 18.252.127.252 private 10.9.1.36
* * * Subnet dev-web-b 10.9.2.0/14
* * * EC2 guac public 18.252.19.152 private 10.9.2.115
* * * Subnet dev-web-c 10.9.3.0/14
* * * EC2 win public 18.253.166.217 private 10.9.3.219
* * dev-range 10.10.0.0/16

* Stage
* * stage-secure 10.4.0.0/16
* * * Subnet stage-secure-a 10.4.1.0/14
* * * Subnet stage-secure-b 10.4.2.0/14
* * * Subnet stage-secure-c 10.4.3.0/14
* * stage-app 10.5.0.0/16
* * * Subnet stage-app-a 10.5.1.0/14
* * * Subnet stage-app-b 10.5.2.0/14
* * * Subnet stage-app-c 10.5.3.0/14
* * stage-web 10.6.0.0/16
* * * Subnet stage-web-a 10.6.1.0/14
* * * EC2 stage-web-moodle public 18.252.16.82 private 10.6.1.67
* * * Subnet stage-web-b 10.6.2.0/14
* * * Subnet stage-web-c 10.6.3.0/14
* * * stage-range 10.11.0.0/16

* Prod
* * prod-secure 10.1.0.0/16
* * * Subnet prod-secure-a 10.1.1.0/14
* * * Subnet prod-secure-b 10.1.2.0/14
* * * Subnet prod-secure-c 10.1.3.0/14
* * prod-app 10.2.0.0/16
* * * Subnet prod-app-a 10.2.1.0/14
* * * Subnet prod-app-b 10.2.2.0/14
* * * Subnet prod-app-c 10.2.3.0/14
* * prod-web 10.3.0.0/16
* * * Subnet prod-web-a 10.3.1.0/14
* * * EC2 prod-edge public 18.252.139.225 private 10.3.1.21
* * * EC2 prod-web-moodle private 10.3.1.178 Currently stopped
* * * Subnet prod-web-b 10.3.2.0/14
* * * Subnet prod-web-c 10.3.3.0/14
* * prod-range 10.12.0.0/16

* default-vpc 172.31.0.0/16
* * Subnet default-a 172.31.0.0/20
* * Subnet default-b 172.31.16.0/20
* * Subnet default-c 172.31.32.0/20


