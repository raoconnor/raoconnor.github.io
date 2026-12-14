---
layout: post
title: "NC2 on AWS and Azure: when bare-metal cloud is cheaper than native cloud"
date: 2026-12-14
---

Bare-metal cloud is not automatically cheaper than native cloud. However it may be worth including NC2 in your business case in specific conditions: such as when you own portable licenses, migration is lift and shift and application transformation is not possible.

## What NC2 is and how you pay for it

NC2 runs the full Nutanix stack (AHV, AOS storage, Prism, Flow) on bare-metal servers inside your own AWS account or Azure subscription. Your VMs move across unchanged, keep their shape, and are managed exactly as they are on-premises.

You pay two bills:

- **The bare-metal node, paid to the cloud provider.** For example, an AWS i4i.metal (64 cores, 1,024 GiB RAM, 8 × 3.75 TB local NVMe) lists at about [$10.98 per hour on demand in us-east-1](https://instances.vantage.sh/aws/ec2/i4i.metal), and about [$5.08 per hour on a 3-year no-upfront commitment](https://calculator.holori.com/aws/ec2/i4i.metal/us-east-1). On Azure, an AN36P node (36 cores, 768 GiB, ~20 TB NVMe) is [$5.49 per hour PAYG in US East 2 and $6.55 in West Europe](https://marketplace.microsoft.com/fr-fr/product/nutanixinc.nc2_azure), with listed reservation discounts of 36% (1 year) and 58% (3 years).
- **The Nutanix software licence, paid to Nutanix.** PAYG is metered per physical core: [NCI Pro $0.104 and NCI Ultimate $0.131 per core-hour](https://www.nutanix.com/en_gb/products/nutanix-cloud-clusters/pricing). That's $6.66 per hour for NCI Pro on a 64-core i4i.metal. Existing on-premises term licences can be moved to NC2 (licence portability), and term pricing is quoted by Nutanix.

Two constraints matter for sizing: clusters start at three nodes ([Azure supports 3 to 28 nodes per cluster](https://learn.microsoft.com/en-us/azure/baremetal-infrastructure/workloads/nc2-on-azure/available-regions-skus)), and you pay for whole servers, whether they are full or not.

## VMs in native cloud cost levers

Native cloud charges per allocated instance, not per server. That can costly for a lift-and-shift VM estate in four ways:

- **No overcommit.** On vSphere or AHV, 3 or 4 vCPUs per physical core is normal for general workloads. On EC2 or Azure VMs, every vCPU you allocate is billed, busy or idle.
- **Fixed instance shapes.** A VM with 4 vCPU and 20 GiB of memory doesn't fit a 4/16 instance, so it lands on an T-Shirt sizes that include memory or CPU you don't need. Across a large estate, rounding up adds up.
- **Per-vCPU Microsoft licensing.** Included licenses such as Windows Server on EC2 or SQL Server Standard and SQL Enterprise is a big uplift to compute only prices. For example a 4-vCPU Windows VM carries about $134 a month in licence fees before any compute - see [If not VMware: Windows Server licence costs](https://raoconnor.github.io/2025/11/14/If-not-VMware-Window-Server-License-Costs.html)
- **Storage billed per provisioned GB.** Storage charged on speed and what you provision, don't assume fast disks when your TCO includes HDD. NC2 nodes come with local NVMe, and Nutanix data reduction applies on top.

These are the levers you test in the business case.

## Six levers that make NC2 cheaper

1. **Nutanix licences you already own.** If you run Nutanix on-premises and move capacity rather than add it, the NCI licence is already paid for. That removes roughly 40% of the NC2.
2. **Windows Server on Azure.** Under Azure Hybrid Benefit terms, [NC2 on Azure counts as a Dedicated Host](https://learn.microsoft.com/ru-ru/azure/baremetal-infrastructure/workloads/nc2-on-azure/about-nc2-on-azure). With Datacenter licences and active SA, you [license every physical core of the host and run any number of Windows VMs](https://learn.microsoft.com/ga-ie/windows-server/get-started/azure-hybrid-benefit). On native Azure VMs, Hybrid Benefit needs [at least 8 core licences per VM](https://learn.microsoft.com/windows-server/get-started/azure-hybrid-benefit).
3. **Long commitments on bare metal.** A 3-year i4i.metal commitment cuts the node price by about 54%. Bare metal is a stable, predictable line item, which suits steady-state estates.
4. **Density.** Packing VMs onto 1 TiB hosts at 4:1 vCPU-to-physical-core or hotter if CPU is lightly used.
5. **DR you only switch on when needed.** NC2 on AWS can [hibernate a cluster to S3 and resume it later](https://www.nutanix.com/products/nutanix-cloud-clusters/aws). You pay for compute only during a test or a real failover.
6. **Migration and exit cost.** Moving VMs unchanged (same IPs if you stretch the network, same tools, same runbooks). For a VMware exit with a deadline, avoided effort can outweighs a few points of infrastructure price.

One caution for AWS: Microsoft [doesn't allow Windows Server licences bought on or after 1 October 2019 on AWS dedicated hosts](https://www.microsoft.com/licensing/faqs/7), with or without SA. SQL Server can go there with SA and License Mobility. Windows-heavy estates on NC2 on AWS therefore depend on older licences. Check your position with a licensing specialist before you build a business case on it.

## When native cloud is still cheaper

- **Linux fleets that fit standard sizes.** With no licence uplift and sensible right-sizing, native EC2 is about half the per-VM cost of NC2 at list prices.
- **Small estates.** Three nodes is the minimum cluster. Below roughly 100 typical VMs, you pay for empty server capacity.
- **Spiky or elastic workloads.** Autoscaling groups, Spot capacity and serverless scale to zero. A bare-metal cluster is sized for the peak plus a spare node.
- **Applications heading to PaaS.** If the database is going to RDS or Azure SQL within a year, don't optimise its VM.
- **Teams that have already right-sized.** The density lever shrinks once instances match real usage. Graviton or AMD instances widen the gap further.

## Decision checklist

NC2 is worth a full business case when three or more of these are true:

- [ ] The estate is steady-state, 150+ VMs, and memory is the binding constraint
- [ ] You already hold portable Nutanix licences, or are exiting VMware and need a like-for-like landing zone
- [ ] Most VMs run Windows, and you're on Azure with Datacenter licences and SA (or on AWS with pre-October 2019 licences)
- [ ] You can commit to 1–3 years of bare-metal capacity
- [ ] DR is a large share of the requirement, and a hibernated or zero-compute target is acceptable for your RTO
- [ ] Replatforming would take longer than your contract or datacentre exit allows

## Conclusion

Bare metal can win on costs, but you need to do some honest math, and then match it with the strategic goals being set out by leadership.
