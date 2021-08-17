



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



aws ec2 create-volume \
--availability-zone "us-gov-east-1a" \
--tag-specifications [{"Key":"name", "Value":"VHD"}] \
--no-encrypted \
--volume-type "gp2" \
--size 80 \
--no-multi-attach-enabled \
--dry-run \
--generate-cli-skeleton \


--iops 1000

[--kms-key-id <value>]
[--outpost-arn <value>]

[--snapshot-id <value>]
[--dry-run | --no-dry-run]
[--tag-specifications <value>]
[--multi-attach-enabled | --no-multi-attach-enabled]
[--throughput <value>]
[--client-token <value>]
[--cli-input-json <value>]
[--generate-cli-skeleton <value>]
```






* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-volume.html
* https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ebs/index.html#cli-aws-ebs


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