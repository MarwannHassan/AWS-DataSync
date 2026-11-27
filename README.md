<p align="center">
  <img src="images/banner.png" alt="Amazon EFS to Amazon S3 with AWS DataSync" width="100%">
</p>

# Amazon EFS to Amazon S3 with AWS DataSync

A shared **Amazon EFS** file system, mounted on an EC2 instance, copied into **Amazon S3** by **AWS DataSync**. Everything lives in one VPC in **N. Virginia (us-east-1)**: the instance writes files into `/mnt/efs`, DataSync reads that file system directly over NFS on port 2049, and the objects land under the `efs-backup/` prefix in the bucket. No agent on the instance, no upload script, and no AWS credentials on the server.

> **This is a build guide, not a captured run.** There are no console screenshots, no resource IDs and no account values in this repository. Every *Expected* line describes the state a step should reach and how to check it.

## Architecture

<p align="center">
  <img src="images/architecture.png" alt="Architecture diagram" width="100%">
</p>

- **Networking:** one VPC (`10.30.0.0/16`) with one public subnet, one internet gateway, and three security groups: SSH from your own address, no inbound for DataSync, and NFS 2049 on the EFS group sourced from the other two.
- **Storage:** a Regional EFS file system, encrypted at rest, with a single mount target in one Availability Zone and Elastic throughput.
- **Data:** six sample files in three directories, including a 5 MB binary, written from the instance into `/mnt/efs`.
- **Transfer:** an EFS source location and an S3 destination location, driven by one task in Basic mode that verifies what it moves and only moves what changed.
- **Proof:** a second execution after adding one file and editing another, plus a SHA-256 comparison between source and destination.

> EC2 never uploads anything. DataSync opens its own network interfaces in the VPC and reads the file system itself, which is why there is no agent to install and nothing to keep running.

## Documentation

The full write-up, with every step, the verification tests, the troubleshooting table and the cleanup order, is in [`docs/`](docs/):

- [EFS to S3 with DataSync (PDF)](docs/AWS-EFS-DataSync-Report.pdf)
- [EFS to S3 with DataSync (Word)](docs/AWS-EFS-DataSync-Report.docx)

## Table of Contents

- [Overview](#overview)
- [AWS Services](#aws-services)
- [Prerequisites](#prerequisites)
- [Cost](#cost)
- [Guide](#guide)
  - [Phase A - Networking](#phase-a---networking)
  - [Phase B - EFS](#phase-b---efs)
  - [Phase C - Instance and mount](#phase-c---instance-and-mount)
  - [Phase D - Bucket and locations](#phase-d---bucket-and-locations)
  - [Phase E - Task, runs and verification](#phase-e---task-runs-and-verification)
- [Verification and Testing](#verification-and-testing)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Cleanup](#cleanup)
- [Repository Structure](#repository-structure)
- [References](#references)

## Overview

A shared **Amazon EFS** file system, mounted on an EC2 instance, copied into an **Amazon S3** bucket by **AWS DataSync**. Everything runs inside one VPC in **N. Virginia (us-east-1)**: the instance writes files into `/mnt/efs`, DataSync reads that file system directly over NFS on port 2049, and the objects land under a prefix in S3. Nothing is installed on the instance to do the transfer, and no DataSync agent is deployed.

> **Scope of this document**
> This is a build guide, not a captured run. It contains no console screenshots, no resource IDs and no account values.
>
> Every *Expected result* describes the state a step should reach and how to confirm it. Nothing here is presented as evidence of a finished run.
>
> Names that look like `marwan-...` are the ones used throughout; anything in `CAPITALS` is a placeholder you replace with your own value.
>

**What gets built**

- **Networking.** One VPC (`10.30.0.0/16`) with one public subnet, one internet gateway and three security groups: EC2, DataSync and EFS.
- **Storage.** A Regional EFS file system with a single mount target in one Availability Zone, encrypted at rest, mounted at `/mnt/efs`.
- **Data.** Six sample files in three directories, including a 5 MB binary, so the transfer has something real to move.
- **Transfer.** An EFS source location, an S3 destination location, and a DataSync task that verifies what it transfers and only moves changed data on later runs.
- **Proof.** A second execution after adding one file and editing another, plus a SHA-256 comparison between source and destination.

**EFS and S3 are not the same kind of storage**

This is the distinction the whole project rests on. EFS is a file system you mount and use like a directory; S3 is object storage you address by key.

| Amazon EFS | Amazon S3 |
| --- | --- |
| File system: directories, file names, POSIX permissions | Object store: buckets, keys, no real directories |
| Mounted on EC2 at a path such as `/mnt/efs` | Reached over the S3 API, the console or a CLI |
| Grows and shrinks with the files inside it | You pay for stored objects and requests |
| Shared by many instances at once, in one Region | Reachable from anywhere with permissions, in one Region |
| Good for working data that applications read and write | Good for durable copies, archives and downstream processing |

**Why DataSync**

- It speaks NFS to EFS and the S3 API to the bucket, so neither side needs a helper process of yours.
- It verifies transferred data with checksums instead of trusting that a copy finished.
- It transfers only what changed on later runs, so a second pass over a large file system is cheap.
- It reports progress, per-object detail and failures to CloudWatch, which a plain `cp` or `aws s3 cp` loop does not.

> **The instance does not upload anything**
> EC2 is only there to create files inside EFS. DataSync opens its own network interfaces in the VPC and reads the file system itself.
>
> So there is no agent on the instance, no S3 credentials on the instance, and no upload script to maintain.
>

**Final architecture**

| Component | Configuration |
| --- | --- |
| Region | `us-east-1` (N. Virginia), single Region |
| VPC | `marwan-datasync-vpc`, `10.30.0.0/16`, one public subnet |
| EC2 | `marwan-datasync-ec2`, Amazon Linux 2023, `t3.micro` |
| EFS | `marwan-datasync-efs`, Regional, General Purpose, Elastic throughput |
| EFS mount point | `/mnt/efs` |
| S3 bucket | `marwan-efs-to-s3-<suffix>`, prefix `efs-backup/` |
| DataSync task | `marwan-efs-to-s3-task`, Basic mode, changed data only |
| Transfer protocol | NFS v4.1 on TCP 2049, TLS 1.2 in transit |
| Monitoring | CloudWatch log group and `AWS/DataSync` metrics |
| Tag on every resource | `Project=efs-to-s3` |

**Data flow**

1. Create the VPC, the subnet and the three security groups.
2. Create the EFS file system and its mount target in one Availability Zone.
3. Launch the EC2 instance in the same subnet and mount EFS at `/mnt/efs`.
4. Write six sample files into the mount.
5. Create the S3 bucket with public access blocked.
6. Create the DataSync EFS source location and the S3 destination location.
7. Create the task, start it, and watch it move and verify the files.
8. Check the objects under `efs-backup/` in the bucket.
9. Add one file and edit another, then run the task again to prove incremental transfer.
10. Compare SHA-256 hashes, review CloudWatch, then delete every resource in order.

Two constraints decide whether DataSync can reach the file system at all: the subnet you give the EFS location must be in the same VPC as the mount target and in an Availability Zone that has one, and the EFS security group must accept NFS from the DataSync security group. Get either wrong and location creation or the transfer fails.

## AWS Services

Six services, each doing one job. Nothing here is optional for the scenario.

| Service | Job in this project |
| --- | --- |
| Amazon VPC | Holds the instance, the EFS mount target and the DataSync network interfaces |
| Amazon EC2 | Runs the Linux instance that creates the sample files inside EFS |
| Amazon EFS | Shared file system that holds the files before and after the transfer |
| AWS DataSync | Reads EFS over NFS, writes to S3, verifies and reports |
| Amazon S3 | Destination for the transferred objects, under the `efs-backup/` prefix |
| AWS IAM | Roles DataSync uses for S3 access and for CloudWatch Logs |
| Amazon CloudWatch | Task logs, per-object detail and transfer metrics |

**No DataSync agent is needed**

```bash
EFS  (AWS managed)
  |
DataSync  (AWS managed)
  |
S3  (AWS managed)
```

All three are AWS storage services in the same account and the same Region, so DataSync provisions its own network interfaces in your VPC and connects to the mount target directly. A DataSync agent exists for the other direction: file systems on your own hardware, on another cloud, or on an NFS server you run. None of that applies here, so there is nothing to download, register or keep running.

> **Where the agent question usually goes wrong**
> DataSync needs network reachability to EFS, not a process on the instance. The instance and DataSync are two independent clients of the same mount target.
>

**What each service is not doing**

- **EC2** does not upload to S3, and holds no S3 credentials.
- **EFS** does not push data anywhere by itself; it has no replication to S3.
- **S3** does not pull from EFS; the task is the only thing that writes the objects.
- **CloudWatch** does not change the transfer; it records it.

## Prerequisites

**Account**

A personal AWS account on pay-as-you-go. No pre-provisioned account, no existing resources and no credits are assumed. The build creates every resource from scratch and deletes all of them at the end.

**Permissions**

| Service | What your identity needs |
| --- | --- |
| VPC | Create VPC, subnet, internet gateway, route table and routes |
| EC2 | Create security groups, launch and terminate instances, create key pairs |
| EFS | Create and delete file systems and mount targets |
| S3 | Create and delete buckets and objects, set Block Public Access |
| DataSync | Create locations and tasks, start executions, read execution details |
| IAM | Create roles and policies, `iam:PassRole`, `iam:CreateServiceLinkedRole` |
| CloudWatch | Create log groups, read logs and metrics |

> **Why IAM matters before you start**
> The S3 location needs a role that can list, read, write and verify objects in the bucket, and the task needs a role that can write CloudWatch Logs.
>
> Choosing *Autogenerate* in the console creates both, which is why this guide never asks you to write a policy by hand. Without `iam:PassRole` that autogeneration fails.
>

**Region**

**US East (N. Virginia), `us-east-1`**, for every resource. A single Region keeps the build simple and avoids inter-Region data transfer charges; nothing in the design depends on being in `us-east-1`.

**Software**

| Software | Needed |
| --- | --- |
| A web browser | Required, for the console |
| PowerShell or any terminal with an SSH client | Required, to reach the instance |
| AWS CLI | Optional, for the checks at the end |
| PuTTY | Optional, if you prefer it to `ssh` |

**Your public IP**

Find it at [checkip.amazonaws.com](https://checkip.amazonaws.com/) and keep it as `YOUR_PUBLIC_IP/32`. The SSH rule uses that single address; port 22 is never opened to `0.0.0.0/0`.

**Names used throughout**

| Resource | Name |
| --- | --- |
| VPC | `marwan-datasync-vpc` |
| EC2 security group | `marwan-datasync-ec2-sg` |
| DataSync security group | `marwan-datasync-sg` |
| EFS security group | `marwan-datasync-efs-sg` |
| EC2 instance | `marwan-datasync-ec2` |
| Key pair | `marwan-datasync-key` |
| EFS file system | `marwan-datasync-efs` |
| Mount point | `/mnt/efs` |
| S3 bucket | `marwan-efs-to-s3-<unique-suffix>` |
| EFS location | `marwan-efs-source` |
| S3 location | `marwan-s3-destination` |
| DataSync task | `marwan-efs-to-s3-task` |

Every resource that supports tags gets `Project=efs-to-s3`. It makes the cleanup at the end easy to verify.

> **Never commit the key pair**
> The `.pem` file is a credential. Keep it outside the repository, and if it leaks, delete the key pair in EC2 and create a new one.
>

## Cost

This build is cheap but not free. Every figure below is a published on-demand price at the time of writing in `us-east-1`; check the current pricing pages before you rely on a number.

| Resource | What drives the cost |
| --- | --- |
| EC2 `t3.micro` | About `$0.0104` per hour while the instance runs |
| Public IPv4 address | About `$0.005` per hour while it is attached |
| EBS `gp3` | 8 GiB of storage, billed per GB-month |
| EFS Standard | Storage per GB-month, plus throughput |
| EFS mount target | Billed per hour per mount target, per Availability Zone |
| DataSync | About `$0.0125` per GB transferred in Basic mode |
| S3 | Storage per GB-month plus request charges |
| CloudWatch Logs | Ingestion and storage of the task logs |

**Free tier**

EFS Standard includes a small monthly allowance for new accounts in their first year, and the EC2 free tier can cover a `t3.micro` for a limited number of hours. Do not assume S3, DataSync or the public IPv4 address are free because the data is small: none of them are covered by an EFS allowance.

**Keeping the cost down**

1. One `t3.micro` instance, stopped or terminated when you are done.
2. One mount target in one Availability Zone instead of one per AZ.
3. Elastic throughput on EFS, so you pay for what you use rather than a provisioned baseline.
4. No NAT gateway: the subnet is public and the instance is reached by SSH from your own address.
5. Basic mode on the task, and manual runs instead of an hourly schedule.
6. Everything in one Region, so no inter-Region transfer charges.
7. A dataset of a few megabytes, not a copy of something large.

**Four-hour example**

Instance up for four hours, public address attached for four hours, 1 GB transferred by DataSync, a small amount of data in EFS and S3.

| Item | Approximate cost |
| --- | --- |
| EC2 `t3.micro`, 4 hours | `$0.0416` |
| Public IPv4, 4 hours | `$0.0200` |
| DataSync, 1 GB | `$0.0125` |
| Total of those three | `$0.0741` |
| EFS, S3, EBS and CloudWatch | Add whatever your usage and allowances produce |

> **The real cost of forgetting**
> A forgotten `t3.micro` with a public address costs about `$11` a month; a forgotten mount target and a bucket of objects add to it quietly.
>
> Cleanup is section 09, and it is not optional.
>

## Guide

Twenty-four steps in five phases. Each phase ends when its checkpoint holds.

### Phase A - Networking

One VPC, one public subnet, three security groups. The subnet is public only so the instance can be reached over SSH without a NAT gateway; NFS is never exposed, because the EFS security group only accepts port 2049 from the other two groups.

**Step 1 - Create the VPC.** Build the network that holds the instance, the EFS mount target and the DataSync interfaces.

*Where:* VPC console > Your VPCs > Create VPC > VPC and more

| Option | Value |
| --- | --- |
| Name tag | `marwan-datasync-vpc` |
| IPv4 CIDR | `10.30.0.0/16` |
| IPv6 CIDR | No IPv6 CIDR block |
| Availability Zones | 1 |
| Public subnets | 1 |
| Private subnets | 0 |
| NAT gateways | None |
| VPC endpoints | None |
| DNS resolution | Enabled |
| DNS hostnames | Enabled |

1. Open the VPC console and choose **Create VPC**.
2. Select **VPC and more** so the subnets, gateway and route table are created with it.
3. Enter the name and `10.30.0.0/16`, choose one Availability Zone and one public subnet, and set private subnets to zero.
4. Leave NAT gateways and VPC endpoints at **None**, keep DNS resolution and DNS hostnames enabled.
5. Create the VPC, then record the VPC ID, subnet ID, subnet CIDR, route table ID and Availability Zone.

**Expected:** VPC `marwan-datasync-vpc` with CIDR `10.30.0.0/16`, one public subnet (AWS usually assigns `10.30.1.0/24`), an internet gateway and a route table with `0.0.0.0/0` pointing at that gateway.

*Why:* Every later resource lives in this VPC, and DataSync creates its network interfaces here. DNS hostnames matter: the mount helper resolves the file system through a DNS name.

**Common problems**

- **The subnet CIDR is not the one in this table.** AWS picks it from the range you gave; record the real value from the console.
- **DNS hostnames left disabled.** The mount then fails with a name-resolution error, and the fix is a VPC attribute change, not a security group change.

**Step 2 - Create the EC2 security group.** Let yourself reach the instance over SSH, and nothing else.

*Where:* EC2 console > Network & Security > Security Groups > Create security group

| Field | Value |
| --- | --- |
| Name | `marwan-datasync-ec2-sg` |
| Description | SSH access to the instance that mounts EFS |
| VPC | `marwan-datasync-vpc` |
| Inbound | SSH, TCP 22, source `YOUR_PUBLIC_IP/32` |
| Outbound | All traffic (default) |

1. Create the group in `marwan-datasync-vpc`.
2. Add one inbound rule: SSH on 22 from **My IP**.
3. Confirm the source ends in `/32`; that is a single address, not a range.
4. Keep the default outbound rule and add the tag `Project=efs-to-s3`.

**Expected:** One security group with a single inbound rule: TCP 22 from your own address.

*Why:* The instance has a public address, so the only thing standing between port 22 and the internet is this rule.

**Common problems**

- **SSH times out later.** Your public address changed, which happens on most home connections. Update the rule rather than widening it.
- **`My IP` shows a private address.** You are behind something that rewrites your address; use the value from a public IP check instead.

**Step 3 - Create the DataSync security group.** Give the DataSync network interfaces a group of their own, with no way in.

*Where:* EC2 console > Security Groups > Create security group

| Field | Value |
| --- | --- |
| Name | `marwan-datasync-sg` |
| Description | Network access for the DataSync EFS location |
| VPC | `marwan-datasync-vpc` |
| Inbound | None |
| Outbound | All traffic (default) |

1. Create the group in the same VPC.
2. Add no inbound rules at all.
3. Keep the default outbound rule and add the tag `Project=efs-to-s3`.

**Expected:** Security group `marwan-datasync-sg` exists with no inbound rules and the default outbound rule.

*Why:* DataSync opens the connection to EFS, so its interfaces only need to send. The EFS group will accept port 2049 from this group by reference, which stays correct whatever private addresses DataSync uses.

**Common problems**

- **Adding an inbound rule here.** Nothing needs to reach DataSync; an inbound rule only widens the surface.

**Step 4 - Create the EFS security group.** Accept NFS from the instance and from DataSync, and from nothing else.

*Where:* EC2 console > Security Groups > Create security group

| Field | Value |
| --- | --- |
| Name | `marwan-datasync-efs-sg` |
| Description | Allow NFS from the instance and from DataSync |
| VPC | `marwan-datasync-vpc` |
| Inbound 1 | NFS, TCP 2049, source `marwan-datasync-ec2-sg` |
| Inbound 2 | NFS, TCP 2049, source `marwan-datasync-sg` |
| Outbound | All traffic (default) |

1. Create the group in the same VPC.
2. Add an NFS rule and choose `marwan-datasync-ec2-sg` as the source instead of a CIDR.
3. Add a second NFS rule sourced from `marwan-datasync-sg`.
4. Save the rules and add the tag `Project=efs-to-s3`.

**Expected:** Two inbound rules on port 2049, both sourced from security groups, and no rule that mentions `0.0.0.0/0`.

*Why:* EFS speaks NFS on TCP 2049. The instance needs it to read and write files; DataSync needs it to read them. Referring to groups rather than CIDRs keeps both rules correct as addresses change.

**Common problems**

- **NFS times out from the instance or from DataSync.** One of the two rules is missing, or the group was created in a different VPC.
- **`mount` hangs instead of failing.** That is the classic symptom of a missing 2049 rule: the packet is dropped rather than refused.

> **Checkpoint**
> Three groups exist in the same VPC: SSH for you, no inbound for DataSync, NFS 2049 from both for EFS.
>
> Port 2049 and port 22 are not open to the internet anywhere.
>

### Phase B - EFS

One file system, one mount target, one Availability Zone. Regional storage with a single mount target is a deliberate demo choice: the data is stored across zones, but clients in other zones cannot reach it.

**Step 5 - Create the EFS file system.** Create the shared file system the instance writes into and DataSync reads from.

*Where:* EFS console > File systems > Create file system > Customize

**General**

| Option | Value |
| --- | --- |
| Name | `marwan-datasync-efs` |
| File system type | Regional |
| Performance mode | General Purpose |
| Throughput mode | Elastic |
| Encryption at rest | Enabled, AWS managed key |
| Automatic backups | Disabled |
| Lifecycle policy | None |

**Network**

| Option | Value |
| --- | --- |
| VPC | `marwan-datasync-vpc` |
| Availability Zone | The zone of your public subnet |
| Subnet | The public subnet from Step 1 |
| Security group | `marwan-datasync-efs-sg` |

1. Open EFS and choose **Create file system**, then **Customize** instead of the quick path, so you control the mount target and its group.
2. Set the name, keep Regional and General Purpose, and choose Elastic throughput.
3. Leave encryption on with the AWS managed key, disable automatic backups, and set no lifecycle policy.
4. In Network, choose the VPC, the Availability Zone and subnet from Step 1, and the EFS security group.
5. Create the file system and wait for the state to move from **Creating** to **Available**, then record the file system ID (`fs-...`).

**Expected:** File system `marwan-datasync-efs` in state **Available**, with one mount target in your subnet and the EFS security group attached.

*Why:* This is the storage layer of the whole project. Everything before it was plumbing; everything after it moves these files somewhere else.

**Common problems**

- **State stuck at Creating.** The mount target is still being built; check the Network tab rather than creating a second file system.
- **Wrong VPC or zone.** The mount target must sit in the same VPC as the instance, and in a zone the instance can reach.

**Step 6 - Verify the mount target.** Confirm the file system has a reachable network endpoint before anything tries to mount it.

*Where:* EFS console > File systems > `marwan-datasync-efs` > Network

| Field | Expected |
| --- | --- |
| VPC | `marwan-datasync-vpc` |
| Availability Zone | Your chosen zone |
| Subnet | Your public subnet |
| Mount target state | **Available** |
| Security group | `marwan-datasync-efs-sg` |

1. Open the file system and the **Network** tab.
2. Check that exactly one mount target is listed and that its state is Available.
3. Record the mount target's IP address; it is useful when testing port 2049 later.

**Expected:** One mount target, state **Available**, in the right subnet, with the EFS security group attached.

*Why:* Clients do not reach EFS through a public address. They reach the mount target inside the VPC over a private address, which is why the subnet and zone matter so much.

**Common problems**

- **Two mount targets in two zones.** Not an error, but it doubles the hourly cost for no benefit in this build.

> **Checkpoint**
> The file system is Available, encrypted, with one mount target in your zone.
>
> You have the file system ID written down; the mount command needs it.
>

### Phase C - Instance and mount

Launch one Linux instance in the same subnet, connect over SSH, install the mount helper and mount the file system at `/mnt/efs`. After this phase the file system behaves like a directory on the server.

**Step 7 - Launch the EC2 instance.** Create the machine that writes the sample files into EFS.

*Where:* EC2 console > Instances > Launch instances

| Option | Value |
| --- | --- |
| Name | `marwan-datasync-ec2` |
| AMI | Amazon Linux 2023, 64-bit x86 |
| Instance type | `t3.micro` |
| Key pair | New: `marwan-datasync-key`, `.pem` |
| VPC | `marwan-datasync-vpc` |
| Subnet | The public subnet from Step 1 |
| Auto-assign public IP | Enabled |
| Security group | `marwan-datasync-ec2-sg` |
| Storage | 8 GiB `gp3`, encrypted |

1. Launch an instance and name it `marwan-datasync-ec2`.
2. Choose Amazon Linux 2023 and `t3.micro`, and create the key pair in `.pem` format, then store it somewhere safe.
3. Pick the VPC and the subnet in the same zone as the mount target, and the EC2 security group.
4. Enable auto-assign public IPv4, set 8 GiB of encrypted `gp3` storage, and add the tag `Project=efs-to-s3`.
5. Launch, wait for **Running** with both status checks passed, and record the public IP, private IP and instance ID.

**Expected:** Instance `marwan-datasync-ec2` in state **Running**, in the right subnet, with a public IPv4 address and the EC2 security group.

*Why:* Something has to put files into the file system, and an instance in the same subnet is the simplest client that behaves like a real one.

**Common problems**

- **Instance type unavailable in this zone.** Try `t3.small` or another small type, and remember the price changes.
- **No public address.** Auto-assign was off, or the subnet is not public; without it SSH from your machine cannot work.

**Step 8 - Connect over SSH.** Open a shell on the instance.

*Where:* PowerShell on Windows, or any terminal with an SSH client

```bash
mkdir C:\AWS\marwan-datasync
move marwan-datasync-key.pem C:\AWS\marwan-datasync\
```

Windows refuses to use a key file that other accounts can read, so restrict it first:

```bash
icacls "C:\AWS\marwan-datasync\marwan-datasync-key.pem" /inheritance:r /grant:r "%USERNAME%:(R)"
```

Then connect, replacing `EC2_PUBLIC_IP` with the address from Step 7:

```bash
ssh -i C:\AWS\marwan-datasync\marwan-datasync-key.pem ec2-user@EC2_PUBLIC_IP
```

1. Create a folder for the key and move the `.pem` file into it.
2. Restrict the file's permissions so only your account can read it.
3. Run the `ssh` command and answer `yes` the first time it asks about the host fingerprint.
4. Confirm the prompt shows `ec2-user` on an address in `10.30.x.x`.

**Expected:** A shell prompt on the instance, similar to `[ec2-user@ip-10-30-1-x ~]$`.

*Why:* The mount helper, the sample files and every later command in this phase run inside this session.

**Common problems**

- **`Permission denied (publickey)`.** Wrong key file, or the wrong user: the Amazon Linux account is `ec2-user`, not `ubuntu` or `ec2`.
- **`Connection timed out`.** The security group no longer matches your current public address, or the instance has no public IP.
- **`UNPROTECTED PRIVATE KEY FILE`.** On Windows this is the `icacls` step; on Linux or macOS use `chmod 400`.

**Step 9 - Install the EFS mount helper.** Install the package that knows how to mount EFS, including over TLS.

*Where:* The SSH session on the instance

```bash
sudo dnf update -y
sudo dnf install -y amazon-efs-utils
rpm -q amazon-efs-utils
```

1. Update the package index.
2. Install `amazon-efs-utils`.
3. Confirm the package is present and note its version.

**Expected:** `rpm -q amazon-efs-utils` prints a version, for example `amazon-efs-utils-2.x-1.amzn2023`.

*Why:* The helper provides the `efs` mount type and the TLS option used in the next step, so the mount line stays short and the connection can be encrypted in transit.

**Common problems**

- **`No match for argument: amazon-efs-utils`.** The instance is not running Amazon Linux 2023, or the repositories are stale: run `sudo dnf clean all` and `sudo dnf makecache`, then search again.

**Step 10 - Mount EFS at /mnt/efs.** Make the file system appear as a directory on the instance.

*Where:* The SSH session on the instance

```bash
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs
df -hT /mnt/efs
mount | grep /mnt/efs
```

Replace `fs-0123456789abcdef0` with the file system ID you recorded in Step 5.

1. Create the mount point.
2. Mount the file system with TLS enabled.
3. Confirm the mount with `df -hT` and `mount`, and list the directory to check it is readable.

**Expected:** `df -hT` shows an `nfs4` file system mounted at `/mnt/efs`, and `mount` prints a line containing `/mnt/efs`.

*Why:* From here on, anything written under `/mnt/efs` is stored in EFS rather than on the instance's own disk. That difference is the point of the whole exercise.

**Common problems**

- **The mount command hangs.** Port 2049 is not allowed from the instance's security group to the EFS group, or the instance is in a zone without a mount target.
- **`Failed to resolve` or `unknown filesystem type 'efs'`.** DNS hostnames are disabled on the VPC, or `amazon-efs-utils` is not installed.
- **`Access denied by server`.** You are not using TLS against a file system that requires it, or the mount helper version is old.

**Step 11 - Create the sample data.** Put a small, realistic set of files into EFS for DataSync to move.

*Where:* The SSH session on the instance

```bash
sudo chown ec2-user:ec2-user /mnt/efs
mkdir -p /mnt/efs/reports /mnt/efs/documents /mnt/efs/images
```

A readme at the root:

```bash
cat > /mnt/efs/README.txt <<'EOF'
EFS to S3 transfer with AWS DataSync

Source: Amazon EFS, mounted at /mnt/efs
Destination: Amazon S3, prefix efs-backup/

These files are stored in Amazon EFS and copied
to Amazon S3 by AWS DataSync.
EOF
```

Two CSV files, so there is something to open and compare later:

```bash
cat > /mnt/efs/reports/customers.csv <<'EOF'
customer_id,first_name,last_name,city
1,Ahmed,Hassan,Cairo
2,Mona,Ali,Alexandria
3,Omar,Khaled,Giza
4,Sara,Mohamed,Cairo
5,Youssef,Mahmoud,Tanta
EOF

cat > /mnt/efs/reports/sales.csv <<'EOF'
order_id,customer_id,product,total
1001,1,Laptop,25000
1002,2,Monitor,7500
1003,3,Keyboard,1200
1004,4,Mouse,500
1005,5,Printer,6500
EOF
```

A text file in `documents/`, a placeholder in `images/`, and a 5 MB binary so the transfer has a file large enough to be interesting:

```bash
cat > /mnt/efs/documents/project-notes.txt <<'EOF'
Cloud storage project

1. Files are created on the EC2 instance.
2. The instance writes them to Amazon EFS.
3. AWS DataSync copies them to Amazon S3.
4. The bucket holds the transferred objects.
EOF

cat > /mnt/efs/images/image-description.txt <<'EOF'
Placeholder for image metadata in the transfer demonstration.
EOF

dd if=/dev/zero of=/mnt/efs/documents/sample-5mb.bin bs=1M count=5 status=progress
```

1. Give your own account ownership of the mount point so you can write to it without `sudo`.
2. Create the three directories.
3. Create each file with the commands shown.
4. List everything with `find /mnt/efs -type f -ls` and check the total with `du -sh /mnt/efs`.

**Expected:** Six files in three directories: `README.txt`, `reports/customers.csv`, `reports/sales.csv`, `documents/project-notes.txt`, `documents/sample-5mb.bin` and `images/image-description.txt`.

*Why:* The transfer needs a source that looks like real data, with nesting and more than one file type, so that the result in S3 is worth inspecting.

**Common problems**

- **`Permission denied` while creating files.** The `chown` did not run, or you are writing outside `/mnt/efs`.
- **Files vanish after a reboot.** They were never on EFS: check that `/mnt/efs` was actually mounted when you created them.

**Step 12 - Verify the data in EFS.** Record the source state before any transfer, so the destination can be compared against it.

*Where:* The SSH session on the instance

```bash
echo "=== mount ==="
df -hT /mnt/efs
echo "=== files ==="
find /mnt/efs -type f
echo "=== customers ==="
cat /mnt/efs/reports/customers.csv
echo "=== count ==="
find /mnt/efs -type f | wc -l
```

1. Print the mount table, the file list and the contents of one CSV.
2. Count the files and write the number down.

**Expected:** The file count is **6**, and `customers.csv` prints the five rows written in Step 11.

*Why:* This is the baseline. Every later check compares the bucket against this list, so an unexplained seventh file would be caught immediately.

**Common problems**

- **Count is not 6.** One of the heredocs in Step 11 failed; the shell reports that when it happens, so scroll back before continuing.

> **Checkpoint**
> Instance running, file system available, mount active at `/mnt/efs`.
>
> Six files exist in EFS and you can read them from the instance.
>

### Phase D - Bucket and locations

Three resources: the bucket that receives the objects, and the two DataSync locations that describe the source and the destination to the service. Locations hold no data; they are how DataSync is told what to read and where to write.

**Step 13 - Create the S3 bucket.** Create the destination for every file in the file system.

*Where:* S3 console > General purpose buckets > Create bucket

| Option | Value |
| --- | --- |
| Bucket type | General purpose |
| Bucket name | `marwan-efs-to-s3-<unique-suffix>` |
| Region | `us-east-1` |
| Object ownership | ACLs disabled, bucket owner enforced |
| Block Public Access | All four settings on |
| Versioning | Disabled |
| Default encryption | SSE-S3 |

1. Choose **Create bucket** and pick a name that is unique across all of AWS; a date and a short random suffix is the easiest way.
2. Confirm the Region is `us-east-1`.
3. Leave Block Public Access fully on, keep ACLs disabled and SSE-S3 encryption, and leave versioning off.
4. Create the bucket, then record its exact name.

**Expected:** Bucket `marwan-efs-to-s3-<suffix>` exists in `us-east-1`, empty, encrypted with SSE-S3, with public access blocked.

*Why:* S3 is the destination. Public access blocked and ACLs disabled mean the only path into the bucket is an IAM role, which is exactly what DataSync will use.

**Common problems**

- **`Bucket name already exists`.** Bucket names are global; change the suffix rather than fighting it.
- **Bucket in the wrong Region.** Delete it and create it again: a DataSync location cannot point at a bucket in another Region from a task in `us-east-1`.

**Step 14 - Create the EFS source location.** Tell DataSync which file system to read, and give it a network path to it.

*Where:* DataSync console > Data transfer > Locations > Create location

| Option | Value |
| --- | --- |
| Location type | Amazon EFS file system |
| File system | `marwan-datasync-efs` |
| Mount path | `/` |
| Subnet | The subnet in the mount target's Availability Zone |
| Security groups | `marwan-datasync-sg` |
| In-transit encryption | TLS 1.2 |
| Access point | None |
| Name | `marwan-efs-source` |

1. Open DataSync in `us-east-1` and choose **Create location**.
2. Select **Amazon EFS file system** and pick `marwan-datasync-efs`.
3. Set the mount path to `/` so the whole file system is in scope.
4. Choose the subnet that has the mount target, and attach `marwan-datasync-sg`.
5. Select TLS 1.2, leave the access point empty, name the location and create it.

**Expected:** Location `marwan-efs-source` of type **Amazon EFS** in state Available.

*Why:* Two conditions decide whether this works: the subnet must be in the same VPC as the file system and in a zone that has a mount target, and the EFS security group must accept 2049 from the group you attach here. Both were set up in Phases A and B.

**Common problems**

- **Location creation fails.** Check the zone, the VPC and the 2049 rule, in that order; the console message is usually generic.
- **You attach the EC2 security group by mistake.** It has no outbound restriction so it may appear to work, but the EFS group does not accept 2049 from it, and the first transfer fails instead.

**Step 15 - Create the S3 destination location.** Tell DataSync which bucket and prefix to write into.

*Where:* DataSync console > Locations > Create location

| Option | Value |
| --- | --- |
| Location type | Amazon S3 bucket |
| Bucket | `marwan-efs-to-s3-<suffix>` |
| Folder | `efs-backup` |
| Storage class | Standard |
| IAM role | Autogenerate |
| Name | `marwan-s3-destination` |

1. Choose **Create location** and select **Amazon S3 bucket**.
2. Pick your bucket and set the folder to `efs-backup`.
3. Choose the Standard storage class.
4. Let the console autogenerate the IAM role, approve it, and create the location.

**Expected:** Location `marwan-s3-destination` of type **Amazon S3**, writing under `efs-backup/`, with a generated role attached.

*Why:* The role is what lets DataSync list, write and verify objects in this bucket. Autogenerating it avoids hand-writing a policy that is either too wide or subtly wrong.

**Common problems**

- **`Access Denied` while creating the location.** Your own identity cannot create roles or pass them; that is `iam:CreateRole` and `iam:PassRole`.
- **A prefix you did not expect.** The folder field is the prefix; an empty value puts objects at the bucket root.

> **Checkpoint**
> One EFS location and one S3 location, both Available, pointing at the right file system and bucket.
>
> The bucket is still empty: a location never copies anything by itself.
>

### Phase E - Task, runs and verification

The task is where the transfer is defined: what to read, where to write, how to verify, and what to do about files that changed or disappeared. Then it runs twice, the second time to prove it only moves what changed.

**Step 16 - Create the task.** Connect the source location to the destination location with the right transfer behaviour.

*Where:* DataSync console > Data transfer > Tasks > Create task

| Option | Value |
| --- | --- |
| Source location | `marwan-efs-source` |
| Destination location | `marwan-s3-destination` |
| Task name | `marwan-efs-to-s3-task` |
| Task mode | Basic |
| Schedule | Not scheduled |
| Transfer mode | Transfer only data that has changed |
| Verify data | Verify only transferred data |
| Overwrite files | Always |
| Keep deleted files | Enabled |
| Bandwidth limit | No limit |
| Include / exclude filters | None |
| CloudWatch log level | Log all transferred objects and files |
| Log group | Autogenerate |

1. Open **Tasks** and choose **Create task**.
2. Select the EFS source location and the S3 destination location.
3. Name the task and choose Basic mode, with no schedule.
4. Set the transfer mode to changed data only, verification to transferred data only, overwrite on and keep deleted files on.
5. Enable CloudWatch logging at object level and let the console create the log group.
6. Review the summary and create the task.

**Expected:** Task `marwan-efs-to-s3-task` in state **Available**, source EFS, destination S3, Basic mode, changed data only, verification on, logging on.

*Why:* These options define what a second run means: unchanged files are skipped, changed files are replaced, files deleted from the source are kept in S3, and everything moved is checksum-verified.

**Common problems**

- **`Create task failed`.** One of the locations is not usable; open each one and check its state before retrying.
- **IAM error about passing a role.** The task needs its own role for CloudWatch Logs; autogenerate it rather than reusing the S3 role.

**Step 17 - Review the configuration.** Confirm the settings before spending a run on them.

*Where:* DataSync console > Tasks > `marwan-efs-to-s3-task`

| Setting | Expected |
| --- | --- |
| Source | EFS, `marwan-efs-source` |
| Destination | S3, `marwan-s3-destination` |
| Task mode | Basic |
| Transfer mode | Changed data only |
| Verification | Transferred data |
| Logging | Enabled |
| Schedule | Not scheduled |

1. Open the task details.
2. Check the source and destination locations.
3. Check the task options and the logging configuration.
4. Confirm the task state is Available.

**Expected:** Every row matches the table, and the task is Available with no error on either location.

*Why:* A task with the wrong verification setting or the wrong prefix will still report success while doing the wrong thing, which is worse than failing.

**Common problems**

- **Verification off.** It cannot be turned on per run; edit the task or recreate it.

**Step 18 - Start the task.** Run the first transfer from EFS to S3.

*Where:* DataSync console > Tasks > `marwan-efs-to-s3-task` > Start

Select the task, open **Actions** and choose **Start**, then confirm with the default options. Each run creates its own execution, which keeps its own status, counters and logs.

| Status | What it means |
| --- | --- |
| Launching | The execution is being prepared |
| Preparing | DataSync compares source and destination to decide what to move |
| Transferring | Files are being copied |
| Verifying | Transferred files are being checksum-verified |
| Success | The run finished and everything it moved verified |

1. Open the task and choose Start with defaults.
2. Confirm the start.
3. Watch the status change as the run progresses.

**Expected:** A new execution appears and moves through Launching, Preparing, Transferring and Verifying before ending at **Success**.

*Why:* Nothing is copied until an execution runs. A task is a definition, not a background process.

**Common problems**

- **Execution ends in Error.** Open the execution details; the cause is almost always the EFS location's network path or the S3 role.
- **Stuck in Preparing.** DataSync is listing both sides; with a small file system this should be seconds, so a long wait points at a permission or network problem.

**Step 19 - Monitor the execution.** Read the run's own numbers rather than assuming they are right.

*Where:* DataSync console > Tasks > `marwan-efs-to-s3-task` > Execution history

| Field | What to check |
| --- | --- |
| Status | Success |
| Files transferred | Matches the number of files you created |
| Bytes transferred | Roughly the size of the data set, about 5 MB here |
| Files failed | Zero |
| Verification | Completed for the transferred files |

1. Open the task and the most recent execution.
2. Read the status, the transferred counts and the failure count.
3. Open the execution details to see the per-file log.

**Expected:** Status **Success**, files failed **0**, and a transferred count consistent with the six files created in Step 11. Counters that include directories can be higher than the file count; the log lists what actually moved.

*Why:* A successful status alone is weak evidence. The counts and the per-file log are what show the transfer did what you meant.

**Common problems**

- **Transferred count is zero.** The mount path or the prefix is wrong, or the file system is empty from DataSync's point of view.
- **Counts look doubled.** The execution log includes directory entries; compare against the file list, not against the total.

**Step 20 - Review the CloudWatch logs.** See the per-object record of the transfer.

*Where:* CloudWatch console > Logs > Log groups

Open the log group DataSync created for the task (its name is derived from the task, and the console shows it on the task's logging tab) and open the stream for the execution you just ran. Basic mode writes a text log, so expect a plain sequence of entries rather than the structured events of Enhanced mode.

1. Open CloudWatch in `us-east-1` and go to **Log groups**.
2. Find the DataSync log group for this task.
3. Open the stream for the latest execution.
4. Read the transfer and verification entries, and note any error lines.

**Expected:** A log stream for the execution, with entries for the files that were transferred and verified.

*Why:* This is the record you would show if someone asked what actually happened during the run.

**Common problems**

- **No log group.** Logging was not enabled on the task, or the task role cannot write to CloudWatch Logs.
- **Empty stream.** The execution may still be running, or it failed before transfer began.

**Step 21 - Verify the objects in S3.** Confirm the files are really in the bucket, with the structure intact.

*Where:* S3 console > Buckets > your bucket > `efs-backup/`

```bash
efs-backup/
  README.txt
  reports/
    customers.csv
    sales.csv
  documents/
    project-notes.txt
    sample-5mb.bin
  images/
    image-description.txt
```

The mapping is direct: `/mnt/efs/reports/customers.csv` becomes `s3://<bucket>/efs-backup/reports/customers.csv`.

1. Open the bucket and the `efs-backup/` prefix.
2. Open each prefix and check the files are there.
3. Download `customers.csv` and open it to confirm the content is the CSV you wrote, not an empty or truncated object.

**Expected:** Six objects under `efs-backup/`, in the same three directories, and the downloaded CSV contains the five rows from Step 11.

*Why:* This is the actual result of the project: data that lived in a file system now exists as objects, without anything being installed to move it.

**Common problems**

- **Prefix is empty.** The execution did not succeed, or the destination location's folder is not the prefix you are looking at.
- **Files missing.** Check the execution log for skipped or failed entries, and check the task's include and exclude filters.

**Step 22 - Run an incremental transfer.** Prove that a second run moves only what changed.

*Where:* SSH session for the change, DataSync console for the run

```bash
cat > /mnt/efs/documents/incremental-test.txt <<'EOF'
Created after the first DataSync execution.

It should appear in Amazon S3 during the next run.
EOF

echo "1006,1,Tablet,12000" >> /mnt/efs/reports/sales.csv

find /mnt/efs -type f
```

Then start the same task again from the console and wait for the new execution to finish.

1. Create one new file and append a row to an existing CSV.
2. Confirm both changes with `find` and by reading the end of the CSV.
3. Start the task again and wait for the second execution to reach Success.
4. Open the bucket and check the new object and the updated file.

**Expected:** A second execution in state **Success**; `efs-backup/documents/incremental-test.txt` exists in the bucket, and `efs-backup/reports/sales.csv` contains the new row `1006,1,Tablet,12000`.

*Why:* The task compares both sides before transferring, so the second run moves one new file and one changed file rather than everything again. That is what makes DataSync usable on a file system that keeps changing.

**Common problems**

- **The new file is not in S3.** The second execution did not finish, or the file was written outside the mount point.
- **The CSV in S3 is unchanged.** The file was not modified inside EFS, or the task was set to skip overwriting.

**Step 23 - Compare checksums.** Verify the transferred content byte for byte, independent of what DataSync reported.

*Where:* The SSH session on the instance, and a shell on your own machine

```bash
# on the instance
sha256sum /mnt/efs/reports/customers.csv
sha256sum /mnt/efs/reports/sales.csv
sha256sum /mnt/efs/documents/incremental-test.txt
```

Download the same three objects from the bucket, then hash them locally. On Windows:

```bash
Get-FileHash .\customers.csv -Algorithm SHA256
Get-FileHash .\sales.csv -Algorithm SHA256
Get-FileHash .\incremental-test.txt -Algorithm SHA256
```

1. Hash the three files on the instance.
2. Download the same three objects from S3 and hash them.
3. Compare each pair.

**Expected:** Each source hash equals its destination hash: `SHA256(source) = SHA256(destination)` for all three files.

*Why:* DataSync already verified the transfer, and this check does not depend on trusting that report. Comparing a file against a different file, or treating an S3 ETag as a SHA-256, proves nothing.

**Common problems**

- **Hashes differ.** The object was replaced after the run, or you hashed a different file; re-download and compare again.
- **ETag does not match the hash.** Expected for multipart uploads; the ETag is not a SHA-256 of the whole object.

**Step 24 - Optional: schedule the task.** Turn a manual run into a recurring one.

*Where:* DataSync console > Tasks > `marwan-efs-to-s3-task` > Edit

| Option | Value |
| --- | --- |
| Scheduling | Enabled |
| Frequency | Hourly or Daily |

1. Open the task and choose **Edit**.
2. Go to the schedule section and enable scheduling.
3. Pick hourly or daily, then save.

**Expected:** The task shows a schedule and runs itself at that interval; the minimum interval AWS allows is one hour.

*Why:* Useful when files change continuously and you want a fresh copy in S3 without starting runs by hand.

**Common problems**

- **A schedule is not replication.** A file written now appears in S3 after the next run, not immediately.
- **Hourly runs on a big file system cost real money.** The price is per GB scanned and transferred, so check the cost section before enabling this.

> **Checkpoint**
> Two executions, both Success: the first full, the second incremental.
>
> Six objects plus one new file in S3, one updated CSV, and matching checksums for the three files you compared.
>

## Verification and Testing

Seven checks, each answering a question with an observation rather than an assumption. Run them in order; the later ones depend on the earlier ones being true.

| # | Question | How to answer it |
| --- | --- | --- |
| 1 | Is the instance connected to EFS? | `df -hT /mnt/efs` and `mount | grep efs` |
| 2 | Are the files really in EFS? | `find /mnt/efs -type f` and count them |
| 3 | Do the locations point at the right places? | DataSync > Locations, check type and target |
| 4 | Did the first transfer work? | Execution status and the objects under `efs-backup/` |
| 5 | Is the transferred data intact? | SHA-256 of source against destination |
| 6 | Does a second run move only changes? | New object and updated CSV after the second execution |
| 7 | Is there a record of the runs? | CloudWatch logs and `AWS/DataSync` metrics |

**Test 1 - The instance sees EFS**

```bash
df -hT /mnt/efs
mount | grep efs
```

**Pass:** an `nfs4` file system mounted at `/mnt/efs`, and a `mount` line that names the file system. **If it fails:** the mount target, the EFS security group or the 2049 rule is the cause, in that order.

**Test 2 - The files are in EFS**

```bash
find /mnt/efs -type f
find /mnt/efs -type f | wc -l
```

**Pass:** six files before the incremental step, in three directories. **If it fails:** a heredoc failed while creating them, or the files were written outside the mount point.

**Test 3 - The locations are correct**

Open **DataSync > Locations** and confirm `marwan-efs-source` is type Amazon EFS on `marwan-datasync-efs`, and `marwan-s3-destination` is type Amazon S3 on your bucket with folder `efs-backup`.

**Pass:** both locations Available, with the expected types and targets. **If it fails:** delete and recreate the location that is wrong; locations cannot be repointed.

**Test 4 - The first transfer worked**

Open the task's execution history: the latest execution should be **Success** with zero failed files. Then open the bucket and the `efs-backup/` prefix and confirm the objects.

**Pass:** Success, and six objects in the same directory structure as the source. **If it fails:** read the execution log before changing anything.

**Test 5 - The data is intact**

Compare SHA-256 hashes of the same file on both sides, as in Step 23. Do this for the two CSVs and the incremental text file.

**Pass:** every pair matches. **If it fails:** re-download the object; a mismatch after a successful verification usually means you hashed a different file.

**Test 6 - Incremental transfer works**

```bash
ls -l /mnt/efs/documents/
```

Then check the bucket for `efs-backup/documents/incremental-test.txt` and read the tail of `efs-backup/reports/sales.csv`.

**Pass:** the new object exists and the CSV ends with the row you appended. **If it fails:** the second execution did not finish, or the change was made outside EFS.

**Test 7 - The runs are recorded**

Open **CloudWatch > Metrics > All metrics > AWS/DataSync** and look at the metrics published for the task, then read the task's log group.

| Metric | What it tells you |
| --- | --- |
| `BytesTransferred` | Volume moved in the run |
| `FilesTransferred` | Items moved, directories included |
| `FilesSkipped` | Items the comparison decided not to move |
| `FilesVerifiedSource` | Source files that passed verification |
| `FilesVerifiedDestination` | Destination files that passed verification |
| `BytesCompressed` | Bytes moved after compression, where applicable |

DataSync publishes these every few minutes and keeps them for 15 months. Not every metric appears in every task mode, and some only exist while an execution is running.

**Pass:** metrics for your task and a readable log stream for the execution. **If it fails:** logging was off on the task, or the task role cannot write to CloudWatch Logs.

## Troubleshooting

Every failure in this build is one of four things: a security group that does not allow the traffic, a subnet or zone without a mount target, an IAM role that cannot reach the bucket, or a task pointed at the wrong prefix. The table starts with the symptom.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| SSH times out | Your public address changed, or the instance has no public IP | Update the `/32` in the EC2 group; check auto-assign |
| `Permission denied (publickey)` | Wrong key file or wrong user | Use `marwan-datasync-key.pem` and `ec2-user` |
| `unknown filesystem type 'efs'` | Mount helper missing | Install `amazon-efs-utils` |
| Mount hangs, then times out | Port 2049 not allowed to the EFS group | Add NFS from the instance group |
| `Failed to resolve` | DNS hostnames disabled on the VPC | Enable DNS resolution and hostnames |
| `Access denied by server` on mount | TLS mismatch or old helper | Mount with `-o tls` and update the package |
| Files disappear after a reboot | They were written outside the mount point | Check `df -hT /mnt/efs` before writing |
| EFS location creation fails | Subnet in a zone with no mount target, or wrong VPC | Pick the subnet that holds the mount target |
| DataSync cannot reach EFS | EFS group does not allow 2049 from the DataSync group | Add the rule sourced from `marwan-datasync-sg` |
| S3 location creation fails | Cannot create or pass an IAM role | Grant `iam:CreateRole` and `iam:PassRole` |
| `AccessDenied` on S3 during a run | Task role lacks bucket permissions | Regenerate the location's role, check the bucket policy |
| Execution ends in Error | A location is unusable | Open the execution log; fix the location |
| Zero files transferred | Wrong mount path, or the file system looks empty | Check the location's mount path and the source listing |
| Objects missing under the prefix | Wrong folder on the destination location, or filters | Check the folder value and the task filters |
| Verification failed | A file changed during the run | Stop writing to the file system and run the task again |
| New file not in S3 | Second execution not finished | Wait for Success, then check the log |
| No logs in CloudWatch | Logging off, or the role cannot write | Enable logging on the task and regenerate the role |

**Commands worth keeping**

```bash
# is EFS mounted?
df -hT /mnt/efs
mount | grep efs

# can the instance reach the mount target on 2049?
nc -vz EFS_MOUNT_TARGET_IP 2049

# what is actually in the file system?
find /mnt/efs -type f -ls
du -sh /mnt/efs

# who owns the mount point?
ls -ld /mnt/efs

# which helper version is installed?
rpm -q amazon-efs-utils
```

If `nc` is missing on Amazon Linux 2023, install it with `sudo dnf install -y nmap-ncat`.

> **Read the execution log first**
> For any failure after the task starts, the execution log names the file and the reason. Changing security groups before reading it usually adds a second problem to the first.
>

## Best Practices

The build is deliberately small: one subnet, one zone, one mount target, no NAT gateway, Basic mode, a few megabytes of data. That is the right shape for a first pass and the wrong shape for production. This section is the difference between the two.

**What this build does not do**

- **It is not replication.** A file written now reaches S3 on the next run, not immediately. Nothing here watches for changes.
- **It survives one Availability Zone.** The file system is Regional, but with a single mount target clients in another zone cannot reach it.
- **It has no backup.** Automatic backups are off to keep the cost down; that is a demo choice, not a recommendation.
- **It trusts one address.** SSH is open to your current public IP, which changes.
- **It moves everything.** There are no include or exclude filters, so the whole file system is in scope.

**Before using this for real data**

1. Put the instance and the mount target in private subnets, reach the instance with SSM Session Manager instead of SSH, and add an S3 gateway endpoint so DataSync traffic to S3 stays private.
2. Create a mount target in every Availability Zone your clients use, and keep clients in the same zone as their mount target.
3. Turn automatic backups on, or copy the bucket to a second location if the S3 copy is the backup.
4. Scope the task with include and exclude filters, and decide deliberately what happens to deleted files.
5. Consider Enhanced mode if you need per-object performance detail or higher throughput, and check that your source and destination pair is supported in that mode.
6. Give the task its own role with permissions limited to the one bucket and prefix, and set a retention period on the log group.
7. Schedule the task only after you know how much data it scans per run, because the price is per GB.
8. Tag everything, including the bucket and the log group, so cost and cleanup stay attributable.

**Choices that matter more than they look**

| Choice | Effect |
| --- | --- |
| Security group references instead of CIDRs | Rules stay correct when addresses change |
| TLS 1.2 in transit | Traffic between DataSync and EFS is encrypted, at a small CPU cost |
| Verify transferred data only | Cheaper than verifying everything; skips files it did not move |
| Overwrite files always | An edited source file replaces the object instead of being skipped |
| Keep deleted files | The bucket keeps a copy after the source file is gone, which is usually what you want in a backup |
| Changed data only | A second run costs the size of the change, not the size of the file system |
| Basic mode | Simplest and cheapest here; Enhanced mode adds metrics and performance you do not need at this size |

> **The one thing to remember**
> DataSync copies; it does not synchronise continuously. Every guarantee in this document is per run, and a run happens when you start it or when a schedule fires.
>

## Cleanup

Delete in this order. Each step removes something the next one depends on, and doing it out of order leaves resources that refuse to delete and keep charging.

1. **Stop any running execution.** DataSync > Tasks > your task > Execution history > Stop, then wait for Stopped.
2. **Delete the task.** DataSync > Tasks > `marwan-efs-to-s3-task` > Delete.
3. **Delete both locations.** DataSync > Locations > `marwan-efs-source` and `marwan-s3-destination`.
4. **Unmount EFS.** On the instance: `sudo umount /mnt/efs`, then confirm `mount | grep efs` prints nothing.
5. **Terminate the instance.** EC2 > Instances > `marwan-datasync-ec2` > Terminate, then check EC2 > Volumes for a leftover volume.
6. **Delete the mount target.** EFS > File systems > `marwan-datasync-efs` > Network > Mount targets > Delete.
7. **Delete the file system.** EFS > File systems > `marwan-datasync-efs` > Delete.
8. **Empty and delete the bucket.** S3 > your bucket > Empty, then Delete. A bucket with objects in it will not delete.
9. **Delete the log group.** CloudWatch > Log groups > the DataSync group for this task.
10. **Delete the generated IAM roles.** The S3 access role and the CloudWatch Logs role created for this task, after confirming nothing else uses them. Do not delete service-linked roles.
11. **Delete the three security groups.** EC2 groups first, then the EFS group; dependencies block the EFS group until the mount target is gone.
12. **Delete the VPC.** Detach and delete the internet gateway, delete the subnet and any custom route table, then the VPC.
13. **Check billing.** Billing and Cost Management > Bills and Cost Explorer, looking at EC2, EBS, EFS, DataSync, S3, CloudWatch and public IPv4.

> **Billing lags behind deletion**
> Usage from an hour ago still appears after the resources are gone. Confirm the resources themselves are deleted first, then look at the bill again later.
>

## Repository Structure

```bash
.
    README.md                the full walkthrough in one file
    .gitignore               keys, .env and editor files
    images/
        banner.png           repository banner
        architecture.png     architecture diagram
    docs/
        AWS-EFS-DataSync-Report.pdf    the same report, paginated
        AWS-EFS-DataSync-Report.docx   the same report, editable
```

There are no screenshots in this repository. Every result in the report is written as the state a step should reach and how to check it, not as a captured console image, and no resource IDs or account values appear anywhere in it.

## References

- Amazon EFS User Guide: [Mounting EFS file systems on EC2 with the mount helper](https://docs.aws.amazon.com/efs/latest/ug/mounting-fs-mount-helper-ec2-linux.html)
- AWS DataSync User Guide: [Creating a location for Amazon EFS](https://docs.aws.amazon.com/datasync/latest/userguide/create-efs-location.html)
- AWS DataSync User Guide: [Creating a location for Amazon S3](https://docs.aws.amazon.com/datasync/latest/userguide/create-s3-location.html)
- AWS DataSync User Guide: [Choosing a task mode](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html)
- AWS DataSync User Guide: [Creating a task](https://docs.aws.amazon.com/datasync/latest/userguide/create-task-how-to.html)
- AWS DataSync User Guide: [Data verification options](https://docs.aws.amazon.com/datasync/latest/userguide/configure-data-verification-options.html)
- AWS DataSync User Guide: [Logging to CloudWatch](https://docs.aws.amazon.com/datasync/latest/userguide/configure-logging.html)
- AWS DataSync User Guide: [Monitoring with CloudWatch metrics](https://docs.aws.amazon.com/datasync/latest/userguide/monitor-datasync.html)
- AWS DataSync User Guide: [Scheduling a task](https://docs.aws.amazon.com/datasync/latest/userguide/task-scheduling.html)
- AWS DataSync: [Pricing](https://aws.amazon.com/datasync/pricing/)
- Amazon EFS: [Pricing](https://aws.amazon.com/efs/pricing/)

Prices, console labels and default settings change. Check the current AWS documentation for both services before you rely on a value in this guide.

---

Built with Amazon EFS, AWS DataSync, Amazon S3, EC2 and VPC security groups in a single Region. This repository documents the build; it contains no screenshots and no captured identifiers, and every result is written as the state a step should reach.
