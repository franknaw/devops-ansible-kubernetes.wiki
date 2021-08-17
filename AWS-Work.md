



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

#### Attache Volume
```
aws ec2 attach-volume \
  --volume-id vol-0af1da521c8a4d7c2 \
  --instance-id i-0cc1dba8c1367f336 \
  --device /dev/sdf \
  --dry-run

{
    "AttachTime": "2021-08-17T19:42:56.381Z",
    "Device": "/dev/sdf",
    "InstanceId": "i-0cc1dba8c1367f336",
    "State": "attaching",
    "VolumeId": "vol-0af1da521c8a4d7c2"
}

aws ec2 detach-volume --volume-id vol-0af1da521c8a4d7c2
{
    "AttachTime": "2021-08-17T19:42:56.000Z",
    "Device": "/dev/sdf",
    "InstanceId": "i-0cc1dba8c1367f336",
    "State": "detaching",
    "VolumeId": "vol-0af1da521c8a4d7c2"
}

aws ec2 delete-volume --volume-id vol-0af1da521c8a4d7c2


```

* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html
* https://docs.aws.amazon.com/cli/latest/reference/ec2/attach-volume.html
* https://docs.aws.amazon.com/cli/latest/reference/opsworks/create-instance.html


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





