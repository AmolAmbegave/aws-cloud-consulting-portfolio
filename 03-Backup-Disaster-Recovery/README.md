# AWS EC2 Backup and Disaster Recovery

## Project Overview

This project demonstrates an AWS EC2 disaster recovery procedure using Amazon EBS snapshots and Elastic Network Interfaces (ENI).

The objective is to recover an EC2 workload onto a replacement instance while preserving its data and network identity.

## AWS Services Used

- Amazon EC2
- Amazon EBS
- EBS Snapshots
- Elastic Network Interface (ENI)
- Amazon VPC
- Linux

## Project Objectives

1. Create backups of EC2 root and additional data volumes.
2. Restore EBS volumes from snapshots.
3. Launch a replacement EC2 instance.
4. Attach restored storage volumes.
5. Reuse the existing ENI where supported.
6. Validate OS boot, network connectivity and application data.

## Architecture

Original EC2 Instance
- Root EBS Volume
- Additional Data EBS Volume
- Existing ENI

Backup
- EBS Snapshots

Recovery
- Replacement EC2 Instance
- Restored EBS Volumes
- Reattached ENI

## Implementation Steps

1. Inspect the original EC2 instance and attached volumes.
2. Create EBS snapshots.
3. Restore volumes from snapshots.
4. Take Backup of Security Group.
5. Gather and store all below information
   
    Instance ID	       i-04babcfdxxxxxxx
    Instance type	     t3.micro
    Availability Zone	 ap-southeast-2a
    AMI / OS	         Amazon Linux 2023
    Root volume ID	   vol-047f83a5cxxxxxxxx
    Data volume ID	   vol-00231dbacxxxxxxxx
    ENI ID	           eni-0c5bf58b2xxxxxxxx
    Private IPv4	     XXX.XX.X.30
    Security Groups	   Demo-sg
    subnet             subnet-0642ac66xxxxxxx
     
7. Disable termination behaviour of ENI
8. Prepare the replacement EC2 instance.
9. Configure the network interface.
10. Attach restored data volumes.
11. Validate filesystem mounts and application data.

## Validation

- EC2 instance reaches running state.
- SSH connectivity works.
- Original data is accessible.
- Filesystem mounts are correct.
- Network connectivity is verified.

## Skills Demonstrated

AWS EC2 | EBS | Snapshots | Disaster Recovery | ENI | Linux | XFS

## Project Status

Documentation and practical validation in progress.

## Disclaimer

This is an independent learning and portfolio project. No customer infrastructure or confidential information is included.
