# Block and file storage: EBS, instance store, EFS, FSx, Storage Gateway

**Why it matters:** choosing the right disk or file system for a workload — and the right type within it — is a whole task statement (3.1) and also a cost topic.

## The options side by side
| | EBS | Instance store | EFS | FSx | S3 |
|---|---|---|---|---|---|
| Kind | block (a disk) | block (a disk) | file system (NFS) | file system (SMB, Lustre, NFS/iSCSI, ZFS) | objects over HTTPS |
| Used by | one instance (Multi-Attach: io1/io2, same AZ) | only the instance on that host | thousands of Linux clients at once | many clients at once | any application, anywhere |
| Lives in | one AZ | the physical host | a Region (or One Zone) | one or more AZs, by type | a Region |
| Survives an instance stop? | yes | **no** | yes | yes | yes |
| Size | you provision it | fixed by instance type | grows automatically | you provision it | virtually unlimited |
| Pick it when | boot disks, databases you run on EC2 | caches, scratch data | shared Linux files | Windows shares, HPC, NetApp, ZFS | data lakes, backups, static content |

## Amazon EBS: network disks for EC2
An **EBS volume** is a durable block device attached to an instance **in the same AZ**. It survives instance stop/start; **snapshots** (incremental, stored in S3) back it up and let you create volumes in other AZs or Regions.

| Type | Media | Best for | Key numbers |
|---|---|---|---|
| **gp3** | SSD | default for most workloads, boot volumes | baseline 3,000 IOPS and 125 MiB/s included; provision up to 80,000 IOPS and 2,000 MiB/s, independent of size (older material: 16,000 IOPS and 1,000 MiB/s) |
| gp2 | SSD | older general purpose | IOPS tied to size |
| **io2 Block Express** | SSD | critical databases needing sustained IOPS, sub-millisecond latency | up to 256,000 IOPS, 4,000 MiB/s, 64 TiB |
| **st1** | HDD | big sequential throughput: logs, ETL, data warehouses | cannot be a boot volume |
| **sc1** | HDD | coldest, cheapest block storage | cannot be a boot volume |

- **gp3 vs gp2**: gp3 lets you buy IOPS and throughput without buying more capacity, and is cheaper per GB — migrating gp2 to gp3 is a common cost fix.
- **Multi-Attach**: one **io1/io2** volume attached to several instances in the same AZ (the app must handle concurrent writes).
- **Encryption** uses KMS; an unencrypted volume is encrypted by copying a snapshot with encryption on. **EBS encryption by default** (a per-Region account setting) encrypts every new volume and snapshot copy, but leaves existing volumes as they are.

## Instance store
Physical disks on the host: **very high IOPS, lowest latency**, but **temporary** — data is lost when the instance is stopped, hibernated or terminated. Use for caches, buffers, scratch data, or replicated data stores that keep copies elsewhere.

## Amazon EFS: shared Linux file system
- **NFS** file system that thousands of Linux instances, containers and Lambda functions mount **at the same time**, across AZs. It **grows and shrinks automatically**; you pay for what you store.
- **Regional** (multi-AZ) or **One Zone** (cheaper, one AZ).
- Throughput modes: **Elastic** (recommended for spiky or unpredictable workloads), Provisioned, Bursting. Performance modes: **General Purpose** (lowest latency, recommended) and Max I/O.
- **Lifecycle management** moves files not accessed for a while to **Infrequent Access** and **Archive** storage classes.

## Amazon FSx: managed specialist file systems
| Service | Pick when |
|---|---|
| **FSx for Windows File Server** | Windows apps, **SMB**, Active Directory, NTFS permissions, DFS |
| **FSx for Lustre** | **HPC, ML training, video processing**: very high throughput, can link to an S3 bucket. **Scratch** file systems are for temporary data (not replicated, lost if a server fails); **persistent** ones replicate data for longer-term use |
| **FSx for NetApp ONTAP** | NFS + SMB + iSCSI from one system, NetApp features, lift-and-shift of NAS |
| **FSx for OpenZFS** | Linux/ZFS workloads moving from on-premises ZFS |

## AWS Storage Gateway: hybrid storage
Software appliance on-premises that exposes cloud storage with a local cache:
- **S3 File Gateway**: NFS/SMB shares whose files are stored as **S3 objects**.
- **FSx File Gateway**: low-latency on-premises access to **FSx for Windows File Server** shares.
- **Volume Gateway**: iSCSI block volumes backed up to AWS (cached or stored modes).
- **Tape Gateway**: virtual tape library for existing backup software, tapes stored in S3/Glacier.

## Exam traps
- Shared storage for Linux instances in several AZs → EFS (EBS is single-AZ, Multi-Attach is same-AZ io1/io2 only).
- Windows file shares with AD → FSx for Windows File Server, not EFS (EFS is NFS for Linux).
- HPC scratch with S3 data → FSx for Lustre.
- Fastest temporary disk, data loss acceptable → instance store.
- Replace on-premises tape backups without changing backup software → Tape Gateway.

## Recap
- EBS: gp3 default (3,000 IOPS / 125 MiB/s baseline), io2 for top IOPS, st1/sc1 HDD for throughput/cold (not bootable).
- EFS = shared NFS for Linux; FSx = Windows, Lustre, ONTAP, OpenZFS.
- Storage Gateway connects on-premises apps to S3, FSx and tape in AWS.
