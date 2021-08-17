



#### Create EBS

```
aws ec2 create-volume \
--availability-zone "us-gov-east-1a" \
--no-encrypted \
--volume-type "gp2" \
--size 500 \
--no-multi-attach-enabled \

{
    "AvailabilityZone": "us-gov-east-1a",
    "CreateTime": "2021-08-17T20:15:16.000Z",
    "Encrypted": false,
    "Size": 500,
    "SnapshotId": "",
    "State": "creating",
    "VolumeId": "vol-028d6b278df87f027",
    "Iops": 1500,
    "Tags": [],
    "VolumeType": "gp2",
    "MultiAttachEnabled": false
}


aws ec2 create-tags \
    --resources vol-028d6b278df87f027 --tags Key=Name,Value=vhd
```

```
aws ec2 describe-volumes --volume-ids vol-028d6b278df87f027
{
    "Volumes": [
        {
            "Attachments": [],
            "AvailabilityZone": "us-gov-east-1a",
            "CreateTime": "2021-08-17T20:15:16.176Z",
            "Encrypted": false,
            "Size": 500,
            "SnapshotId": "",
            "State": "available",
            "VolumeId": "vol-028d6b278df87f027",
            "Iops": 1500,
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

#### Attache Volume
```
aws ec2 attach-volume \
  --volume-id vol-028d6b278df87f027 \
  --instance-id i-0cc1dba8c1367f336 \
  --device /dev/sdf \
  --dry-run

{
    "AttachTime": "2021-08-17T20:18:14.689Z",
    "Device": "/dev/sdf",
    "InstanceId": "i-0cc1dba8c1367f336",
    "State": "attaching",
    "VolumeId": "vol-028d6b278df87f027"
}


aws ec2 detach-volume --volume-id vol-028d6b278df87f027
{
    "AttachTime": "2021-08-17T19:42:56.000Z",
    "Device": "/dev/sdf",
    "InstanceId": "i-0cc1dba8c1367f336",
    "State": "detaching",
    "VolumeId": "vol-028d6b278df87f027"
}

aws ec2 delete-volume --volume-id vol-028d6b278df87f027


```
* https://docs.aws.amazon.com/cli/latest/reference/ebs/
* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html
* https://docs.aws.amazon.com/cli/latest/reference/ec2/attach-volume.html
* https://docs.aws.amazon.com/cli/latest/reference/opsworks/create-instance.html
* https://docs.aws.amazon.com/cli/latest/reference/ec2/delete-volume.html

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





