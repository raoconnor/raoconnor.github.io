# From Keynote to GA: Following the Chicago Roadmap Through 2026

Dec 5, 2026 · @Russell OConnor · *Draft — approx. 8-minute read*

![import-model](https://raoconnor.github.io/docs/assets/images/next-26.png) 

#### Nutanix .NEXT 2026 (April 7-9) in Chicago had plenty of announcements of integrations or new products, and like all conference keynotes many of these were roadmap items scheduled for GA in the second half of this year.

#### With a few weeks of 2026 left, it's a fair moment to check what shipped and has been declared as generally available by Nutanix or its partners.

## Shipped and GA

| Announcement | Promised in April | Status at 5 Dec 2026 | Ref |
| --- | --- | --- | --- |
| NUS 5.3, Data Lens 2.0, NCM 2.0, NC2 on AWS GovCloud, vVols-to-AHV zero-copy migration, MongoDB integration | GA at launch| **GA**  | [1] |
| Service Provider Central (SP Central) | GA in H2 2026 | **GA** — August 2026 | [5][6] |
| Nutanix Enterprise AI 2.8 with GA MCP Gateway | Part of the Agentic AI story | **GA** — 26 Aug 2026 | [5][14] |
| NKP Metal (bare-metal Kubernetes) | GA in H2 2026 | **GA** in NKP 2.19 — 22 Oct 2026 | [7] |
| Dell PowerStore as external storage | Early access, GA planned | **Available** with NCI 7.6 — 28 Jul 2026 | [8] |
| GC2 on AWS European Sovereign Cloud | "Later this year" | **GA** (Germany region) — 28 Jul 2026 | [9] |
| NC2 on Google Cloud with C3 bare metal and Hyperdisk | H2 2026 | **Live** with NCI 7.6 — July 2026 | [10] |
| NetApp ONTAP as external storage for AHV | Later in 2026 | **Available** — 27 Oct 2026 | [11][12] |
| NetApp Shift Toolkit zero-copy migration | Part of the NetApp story | "soon" | [11] |
| NUS RDMA acceleration for S3 object storage | Later in 2026 | **Early access** only (Sept 2026) | [13] |
| Neocloud multitenant AI portal and NCM usage-based metering | GA in H2 2026 | No GA announcement found | [3] |
| FlexPod with Nutanix (Cisco + NetApp) | Later in 2026 | No GA announcement found | [4][15] |
| "Nutanix Agentic AI" as a complete solution | Full solution in H2 2026 | Main components GA; no single GA statement found | [1][5] |

In short: most of the infrastructure and storage-choice roadmap and Kubernetes story has landed.

## What shipped: storage choice and hybrid cloud

The theme that matters most to VMware-exit customers: Is can I run AHV without throwing away the storage they already own.

**Dell PowerStore** arrived first. Dell and Nutanix announced it on 28 July. It joins PowerFlex, which was the first external array integrated with Nutanix Cloud Platform.

**Pure Storage** (now Everpure) was there before Chicago. Nutanix with FlashArray went GA in December 2025.


**NetApp ONTAP** became available October 2026. It connects AHV compute clusters to existing NetApp arrays over NFS.
- Note that Fibre Channel is not supported for external storage, so an ONTAP system serving vSphere over FC will need an NFS path for AHV [12b].


What has *not* landed yet is the NetApp Shift Toolkit integration for zero-copy, data-in-place VM conversion. In the October announcement it was still described as coming "soon". For many that is the feature that turns a migration project into a weekend job, so it's worth watching.

On the hybrid cloud side, both items have shipped. **GC2 on the AWS European Sovereign Cloud** went GA on 28 July, starting with the Germany region. **NC2 on Google Cloud** gained diskless C3 bare-metal nodes using Hyperdisk as primary storage.

## What shipped: Kubernetes and the AI building blocks

**NKP Metal** is the clearest example of a roadmap item that arrived as promised. It was in early access at .NEXT and shipped in NKP 2.19, which Nutanix announced as generally available on 22 October. The release brings bare-metal Kubernetes under the same declarative control plane as virtualised clusters, using Foundation Central for node discovery and provisioning.

On the AI side, **Nutanix Enterprise AI 2.8** went GA on 26 August, including a generally available MCP Gateway inside Nutanix Agent Gateway for controlling how agents connect to tools and data.

**SP Central**, the multitenant control plane aimed largely at service providers leaving the VMware Cloud Service Provider programme, entered GA in mid-August. That's on time, and it's a big deal for regional providers who need a credible multitenant IaaS platform.

## What this means if you're planning a VMware exit

For the enterprise infrastructure architect, 2026 delivered most of what was promised.

1. **External storage is now a real design option, not a slide.** PowerFlex, PowerStore, Everpure FlashArray and NetApp ONTAP are all supported with AHV. The "we can't leave vSphere because of our storage estate" argument is a lot weaker than it was a year ago. Check the protocol, though: these integrations are NFS or NVMe/TCP, not Fibre Channel.
2. **Bare-metal Kubernetes is GA.** If you've been holding off on NKP until bare metal was supported, NKP 2.19 is the version to test.
3. **Sovereign cloud options in Europe are real.** GC2 in the AWS European Sovereign Cloud gives European organisations a documented sovereign landing zone for Nutanix workloads.

One more thing to watch: Nutanix has just announced **Nutanix Element**, aimed at small environments of up to four nodes, in both HCI and compute-only form with external arrays from Dell, Everpure, Lenovo and NetApp. Global availability is expected in early 2027. It deserves its own check-in at .NEXT 2027.

## Verdict

Compared with the April keynote, Nutanix has delivered on time on most of its infrastructure and platform promises, slightly late on NetApp, and not yet on the neocloud AI layer and RDMA. That's a better record than most vendors manage between keynote and GA.

*All statuses are as of 5 December 2026 and are based on public announcements. Check the references, and the official release notes, before relying on any of them.*

## References

1. Nutanix press release, "Nutanix Delivers Complete Platform for the Agentic AI Era", 7 Apr 2026 — https://www.nutanix.com/press-releases/2026/nutanix-delivers-complete-platform-for-the-agentic-ai-era
2. heise, "Nutanix: AI Platform, Bare-Metal Kubernetes, and Neocloud Services", Apr 2026 — https://heise.de/-11252968
   - 2b. heise, "Nutanix: Partnerships with NetApp and Cisco lower VMware migration hurdle", Apr 2026 — https://www.heise.de/en/news/Nutanix-Partnerships-with-NetApp-and-Cisco-lower-VMware-migration-hurdle-11249671.html
3. Nutanix press release, "Nutanix to Extend Nutanix Agentic AI, Empowering Neoclouds to Deliver Higher Value AI Services", 7 Apr 2026 — https://www.nutanix.com/press-releases/2026/nutanix-to-extend-nutanix-agentic-ai-empowering-neoclouds-to-deliver-higher-value-ai-services
4. Nutanix/NetApp press release, "Nutanix and NetApp Form Strategic Alliance with New Integration for a Modern Cloud Platform", 7 Apr 2026 — https://www.netapp.com/newsroom/press-releases/news-rel-20260407-695711/
5. Nutanix press release, "Nutanix Gives Enterprises the Freedom to Run Production Agentic AI Their Way", 26 Aug 2026 — https://www.nutanix.com/press-releases/2026/nutanix-gives-enterprises-the-freedom-to-run-production-agentic-ai-their-way
6. Nutanix Community blog, "SP Central Enters GA", 15 Aug 2026 — https://next.nutanix.com/community-blog-154/sp-central-enters-ga-the-control-tower-service-providers-have-been-waiting-for-45754
7. Nutanix blog, "Production AI Meets Dual Native Choice with NKP 2.19", 22 Oct 2026 — https://www.nutanix.com/blog/production-ai-meets-dual-native-choice-with-nkp (see also NKP 2.19 product update: https://next.nutanix.com/product-updates/nutanix-kubernetes-platform-nkp-2-19-45966)
8. Virtualization Review, "Nutanix NCI 7.6 Adds Dell PowerStore Support", 28 Jul 2026 — https://virtualizationreview.com/articles/2026/07/28/nutanix-nci-7-6-adds-dell-powerstore-support.aspx (Nutanix blog: https://www.nutanix.com/blog/dell-powerstore-and-nutanix-cloud-platform)
9. Nutanix blog, "Nutanix Government Cloud Clusters is Now Generally Available in the AWS European Sovereign Cloud", 28 Jul 2026 — https://www.nutanix.com/blog/nutanix-government-cloud-clusters-is-available-in-aws-european-sovereign-cloud
10. Nutanix blog, "NC2 on Google Cloud: The First 6 Months", 28 Jul 2026 — https://www.nutanix.com/blog/nc2-on-google-cloud-the-first-6-months
11. Nutanix blog, "Nutanix Cloud Platform with NetApp is Now Available", 27 Oct 2026 — https://www.nutanix.com/blog/reclaiming-control-delivering-virtualization-freedom
12. NetApp blog, "Preserving choice and freedom for virtualization" (NCI version reference) — https://www.netapp.com/blog/simplify-virtualization-migration-modernization/
    - 12b. Raj Patel, "NetApp ONTAP as External Storage for Nutanix AHV: How It Works and What to Check" (community, not official) — https://rajpatel.co/?p=1763
13. Nutanix Tech Center, "Accelerating Objects Storage Performance with NUS Elite and S3/RDMA (Early Access)", 16 Sep 2026 — https://www.nutanix.com/tech-center/blog/accelerating-objects-storage-performance-with-nus-elite-and-s3-rdma
14. Blocks & Files, "Nutanix adds more rooms to its agentic AI building", 26 Aug 2026 — https://www.blocksandfiles.com/hci/2026/08/26/nutanix-adds-more-rooms-to-its-agentic-ai-building/5292580
15. HCI Insights, "Cisco at Nutanix .NEXT 2026" — https://www.hci-insights.com/cisco-at-nutanix-next-2026/
16. CXOToday, "Virtualization Vendors Court Small IT Environments as VMware Alternatives Multiply", Dec 2026 — https://cxotoday.com/hardware/virtualization-small-it-environments-nutanix-element/

Tags: #NutanixStories #.Next #Nutanix #MCX #MCExperts #NutanixMCX #MulticloudExperts
