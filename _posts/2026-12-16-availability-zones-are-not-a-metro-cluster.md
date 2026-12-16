

# Availability Zones are not a metro Cluster

## moving from a stretched on-premises cluster to a multi-AZ cloud region doesn't automatically give your virtual machines the same protection. 

About an 8-minute read.


![metro-dc](https://raoconnor.github.io/docs/assets/images/twin-datacenters.png) 

## The assumption

I hear a version of this conversation regularly. A customer runs a metro cluster: two data centres a few kilometres apart, storage replicated synchronously between them, and a witness at a third location to arbitrate if the sites lose contact. It might be Nutanix Metro Availability, a VMware vSphere Metro Storage Cluster, or a storage-array stretched cluster. Whatever the product, the outcome is the same. If a site fails, the virtual machines restart on the surviving site with no data loss, and nobody had to redesign an application to get that.

Then the cloud conversation starts. The public cloud region has three availability zones, each with its own power, cooling and networking, a couple of milliseconds apart. That sounds a lot like two metro sites plus a witness, so the assumption is that moving to a region with multiple availability zones gives the same protection.

It can. But only if the workload is built for it, and that is the part that tends to get missed.

The core difference is simple: **in a metro cluster, high availability is a property of the infrastructure. In the public cloud, high availability is a property of the application architecture.**

## How cloud-native applications use availability zones

Cloud-native applications don't expect any single server to survive. They assume instances will fail, and they spread the risk across zones.

A typical pattern looks like this:

- **A regional entry point.** A load balancer such as AWS Application Load Balancer or Network Load Balancer, Azure Load Balancer (Standard, zone-redundant) or Azure Application Gateway sits in front of the application. It is itself spread across zones, and it health-checks every instance behind it.
- **Stateless compute in every zone.** Web and application servers run in an Auto Scaling group (AWS) or Virtual Machine Scale Set (Azure) with instances in two or three zones. When an instance or a whole zone fails, the load balancer stops sending it traffic and the scaling group replaces the capacity elsewhere.
- **State pushed into regional managed services.** Session data, files and databases live in services that handle replication for you: Amazon RDS Multi-AZ or Aurora, Azure SQL Database with zone redundancy, S3 or zone-redundant storage, DynamoDB or Cosmos DB, managed caches.
- **DNS for the next level up.** Route 53, Azure Traffic Manager or Front Door move traffic between regions if you need protection beyond a single region.

When a zone goes down, nothing "fails over" in the traditional sense. The surviving instances simply keep serving requests, the load balancer routes around the gap, and users may not notice at all. That is better than a metro cluster restart, but it only works because the application was designed to run as many interchangeable copies with no important state on any one of them.

## What VM high availability actually means in an availability zone

Now take a traditional virtual machine: one Windows or Linux server running an application that stores its state locally. Lift and shift it into the cloud and here is what you get.

A VM lives in one zone. Its disks live in that zone too. An Amazon EBS volume is tied to a single availability zone, and a standard Azure managed disk (locally redundant storage) is tied to the zone of its VM. Nothing is synchronously copying that VM to another zone.

Both providers do protect against **host failure**. AWS EC2 automatic recovery and Azure service healing will restart a VM on healthy hardware. But that restart happens **within the same zone**. It is the equivalent of vSphere HA or AHV HA inside one site, not a metro failover.

If you lose the zone, the VM is down until the zone comes back or you recover it somewhere else. To get closer to metro behaviour for a single VM you have to add it yourself:

- **Asynchronous replication with orchestrated failover**: Azure Site Recovery supports zone-to-zone replication, and AWS Elastic Disaster Recovery can replicate to another zone or region. This gives you an RPO measured in seconds to minutes, not zero, and an RTO that depends on runbooks, boot time and any IP or DNS changes.
- **Zone-redundant disks (Azure)**: Premium SSD and Standard SSD zone-redundant storage (ZRS) disks replicate synchronously across three zones. A ZRS disk can be attached to a VM in another zone, or shared by a Windows Server Failover Cluster spanning zones. Latency is a little higher than locally redundant disks, and you still need clustering or automation to move the workload.
- **Backup and restore**: the lowest-cost option, with the longest RPO and RTO.

None of these is free, and none of them is automatic in the way a witness-driven metro failover is.

## What it does to cost

On premises, a metro cluster is an up-front investment: two sites, double hardware capacity, inter-site links and licensing. Once it is built, **every VM on the cluster gets site-level protection at no extra cost per workload.**

In the cloud, the model flips. You pay for resilience **per workload**, every month:

- **Redundant compute.** Two or more instances instead of one. To survive the loss of one zone out of three without losing capacity, you need roughly 50% headroom across the remaining zones.
- **Load balancers.** An hourly charge plus a usage-based charge for traffic processed.
- **Managed database high availability.** A Multi-AZ or zone-redundant database typically costs close to double its single-zone equivalent, because there is a standby replica.
- **Cross-zone data transfer.** On AWS, data crossing availability zones costs $0.01/GB in each direction, so effectively $0.02 for every GB that moves. Chatty applications and replication traffic add up fast. Azure removed inter-zone data transfer charges in 2024, which changes the maths between the two providers.
- **Premium storage.** On Azure, the single-VM SLA tier depends on the disk type, so the cheapest disks also come with the weakest commitment.
- **Replication and DR tooling.** Azure Site Recovery and AWS Elastic Disaster Recovery are licensed per protected server, and you pay for the replicated storage.

From a FinOps perspective, the cost of availability becomes visible and attributable, which is healthy. It also means that every application team now has a real decision to make about how much availability it is willing to pay for.

## Single-VM SLAs: AWS and Azure vs a metro cluster

Here is what the providers commit to for a single VM, and what it means in downtime per month (based on a 30.4-day month).

| Deployment | Monthly uptime SLA | Allowed downtime per month |
|---|---|---|
| AWS: single EC2 instance (Instance-Level SLA) | 99.5% | about 3 h 39 min |
| AWS: instances across 2+ AZs (Region-Level SLA) | 99.99% | about 4 min |
| Azure: single VM, Premium SSD or Ultra Disk | 99.9% | about 44 min |
| Azure: single VM, Standard SSD | 99.5% | about 3 h 39 min |
| Azure: single VM, Standard HDD | 95% | about 36 h |
| Azure: 2+ VMs in an Availability Set | 99.95% | about 22 min |
| Azure: 2+ VMs across 2+ Availability Zones | 99.99% | about 4 min |
| Single VM on a metro cluster | No vendor SLA; you design and own it | Site loss: RPO zero, automatic restart on the surviving site in minutes |

Three things stand out.

First, **the 99.99% figures only apply to two or more instances spread across zones.** That is the cloud-native pattern above. A single VM gets 99.5% on AWS and, at best, 99.9% on Azure.

Second, **a cloud SLA is a promise of service credits, not a promise of uptime.** If AWS misses the 99.5% single-instance commitment, you get a percentage of that instance's monthly bill back. Your business loses far more than that during an outage.

Third, **a metro cluster has no comparable number, because you own the outcome.** There is no service credit. But architecturally, a single VM on a metro cluster survives the loss of an entire site with zero data loss and an automatic restart. A single VM in one availability zone does not survive the loss of its zone without extra design and extra cost. It's not a fair like-for-like comparison, and that is exactly the point.

To be fair to the cloud, metro clusters are not magic either. A VM still restarts, so there is a short outage. Both sites usually sit in the same metropolitan area, synchronous replication needs low latency between sites (typically under 5 ms), and misconfigured witnesses or split-brain scenarios are real risks. Availability depends heavily on how well the platform is operated and patched.

## The workloads that don't fit the cloud-native model

All of this would be academic if every application could be rebuilt as stateless containers behind a load balancer. Most enterprises can't do that. They still run thousands of virtual machines on Windows and Linux, often packaged applications from software vendors, with no clear path to replace them. For these workloads, it helps to sort them into two groups.

**1. Applications with replication built in.** Some enterprise software already knows how to run as a pair or a group, and these map well to availability zones:

- **Active Directory**: domain controllers replicate among themselves. Put at least one in each zone and losing a zone is a non-event.
- **Databases**: SQL Server Always On availability groups, Oracle Data Guard, PostgreSQL streaming replication and similar technologies keep a replica in another zone, with an internal load balancer or listener providing a floating endpoint.
- **SAP**: SAP HANA System Replication for the database, ASCS/ERS enqueue replication for central services, and application servers spread across zones, tied together with Pacemaker or Windows failover clustering.

These need careful design, double the compute (and often double the licensing), but they deliver real zone-level resilience, sometimes better than a metro cluster because failover can happen without a reboot.

**2. Stateful applications on a single server.** This is the uncomfortable group: the line-of-business application with a local database, the file server, the licence-locked server, the vendor appliance that is only supported as one VM. All of the important state lives on one machine in one place.

On a metro cluster, these workloads are protected by the platform without anyone touching them. In a public cloud availability zone, **losing that zone is an outage.** Recovery means replication tooling with a non-zero RPO, a restore from backup, or waiting for the zone to come back.

For these workloads, the options are to accept the risk and document it, add replication and test failover regularly, keep them on a metro platform on premises, or bring the metro capability with you. Nutanix Cloud Clusters (NC2), for example, can run AHV Metro Availability across availability zones, which restores infrastructure-level protection for VMs that can't be re-architected.

## The question to ask

Before assuming that a multi-AZ region replaces a metro cluster, go through the application estate and ask one question for every workload: **can this application survive losing a server without anyone noticing?**

If the answer is yes, availability zones and regional services will likely give you better resilience than you have today. If the answer is no, the availability zones are just three places for the VM to be unavailable from, unless you design and pay for something more.

---

**Sources**

- [Amazon Compute Service Level Agreement](https://aws.amazon.com/ec2-sla/)
- [Azure SLA for Virtual Machines](https://www.azure.cn/en-us/support/sla/virtual-machines/index.html)
- [Microsoft Learn: Best practices for high availability with Azure VMs and managed disks](https://learn.microsoft.com/azure/virtual-machines/disks-high-availability)
- [Azure: Update on inter-availability zone data transfer pricing](https://azure.microsoft.com/updates/update-on-interavailability-zone-data-transfer-pricing)
- [AWS Architecture Blog: Exploring data transfer costs for AWS managed databases](https://aws.amazon.com/blogs/architecture/exploring-data-transfer-costs-for-aws-managed-databases)
- [Nutanix: Ensuring resilient mission-critical applications](https://www.nutanix.com/blog/ensuring-resilient-mission-critical-applications)
- [Nutanix: Design overview of AHV Metro on NC2 on AWS](https://www.nutanix.com/blog/design-overview-ahv-metro-on-nutanix-cloud-clusters-nc2-on-aws)
