---
layout: post
title: "Video: Private AI on Nutanix Enterprise AI, from bare AHV to a governed, costed endpoint"
date: 2026-12-10
categories: [ai, nutanix]
tags: [Nutanix Enterprise AI, NAI, NKP, AHV, GPU, Agent Gateway, AI inference]
---

Most AI demos start at the chat window. This one starts at the hardware.

In this video I walk slowly through a working Nutanix Enterprise AI (NAI) lab, from the AHV cluster up to a private, governed and costed AI endpoint. It is the companion to my blog series, *The real cost of AI inference: public API vs. private on Nutanix Enterprise AI*. The posts explain the why. The video shows the how.

**[▶ Watch the video](VIDEO_LINK)** (about 18 minutes)

## Who it is for

It's aimed at infrastructure and cloud architects. If you run VMware or Nutanix today and someone has asked you to "stand up some AI", this is what that looks like on a platform you already know. I keep AI-developer detail light and focus on what you need to build, operate and pay for.

## The lab

The environment is deliberately ordinary:

- **4-node AHV cluster**, managed from **Prism Central**
- **One NVIDIA Tesla T4 GPU per host**, passed through to a Kubernetes worker
- **Nutanix Kubernetes Platform (NKP) 2.17** running Kubernetes 1.34, with CPU workers and a dedicated GPU node pool
- **Nutanix Enterprise AI 2.7** on top, with Nutanix Files as the model store

The T4 is a lab-grade card, not on NAI's production-validated GPU list. That is part of the point. With 16 GB of GPU memory you size the model to the card, and the video shows that trade-off honestly.

## What the video covers

**1. The environment (about 4 minutes).** This is the part most demos skip and the part readers of my blog ask about most. I go through the AHV hosts, the GPU, Prism Central, the NKP clusters and node pools, the GPU node advertising `nvidia.com/gpu`, and the VMs and capacity the whole stack needs. The message is that private AI is a normal Nutanix cluster plus a GPU, an NKP cluster and NAI. There is nothing exotic in it.

**2. A tour of the NAI console.** Models, endpoints, API keys and the gateway. Those four ideas are the whole product for this video.

**3. Deploying a private model.** I pick a model sized to the GPU, create an endpoint and watch it go active. The weights live on storage in my data centre, and prompts and responses never leave the cluster.

**4. Testing the endpoint.** First in the UI, then with `curl` against the OpenAI-compatible API. That proves any application can use it. I point out the token counts in the response because they come back in the cost section.

**5. Adding a public provider through the gateway.** Using Nutanix Agent Gateway, I register a public model alongside the private one. The same URL, key and code reach either model by changing one field. Private versus public isn't either/or: developers write to one API, and you decide which requests can leave the building.

**6. Governance.** I scope API keys so a "clinical" app can only reach the private model and is refused by the public one. I use RBAC for who can deploy, and set token rate limits so a runaway script can't run up a bill. That turns data sovereignty into a setting you can show an auditor, not just a promise.

**7. Observability and cost.** I show requests, tokens and latency per key, the traffic split between private and public, and GPU utilisation. Then I turn the token counts into money: cost per million tokens on private infrastructure compared with a public provider, and where the break-even sits.

## The takeaway

One AHV cluster, a GPU, NKP and NAI give you three things:

- a private model for sensitive data
- a governed route to public models for everything else
- a cost per token you can defend in a business case

The private platform costs the same whether you use it or not, while a public API scales with use. Knowing where those two lines cross is the business case.

## Read more

This video pairs with the posts in the series:

- [Sizing an AI Test Environment, Part 1: Choose the Hardware](PART1_LINK). The sizing behind the lab you see in the video.
- [Data sovereignty and AI inference](SOVEREIGNTY_LINK). When public is fine and when it isn't.
- *What a public API really costs* (coming soon). The full cost comparison behind segment 7.

Next up is Video 2, a VMware-to-AHV migration with Nutanix Move.

If you have questions about the lab build, especially getting a GPU node pool working on NKP, leave a comment. That part had a few lessons of its own and may get a post of its own.
