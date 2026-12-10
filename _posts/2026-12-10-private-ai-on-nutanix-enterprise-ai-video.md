
Most AI demos start at the chat window. This one starts at the hardware.

In this video I walk slowly through a working Nutanix Enterprise AI (NAI) lab, from the AHV cluster up to a private, governed and costed AI endpoint. It is the companion to my blog series, *The real cost of AI inference: public API vs. private on Nutanix Enterprise AI*. The posts explain the why. The video shows the how.



<a href="https://youtu.be/B0BNxSBwjho" target="_blank" rel="noopener">
  <img src="https://raoconnor.github.io/docs/assets/images/video-link.jpg"
       alt="Watch: Nutanix Enterprise AI Walkthrough" style="width:30%;">
</a>

## Who it is for

It's aimed at infrastructure and cloud architects. If you run VMware or Nutanix today and someone has asked you to "stand up some AI", this is what that looks like on a platform you already know. I keep AI-developer detail light and focus on what you need to build, operate and pay for.

## The lab

The environment is a HPOC provided by Nutanix:

- **4-node AHV cluster**, managed from **Prism Central**
- **One NVIDIA Tesla T4 GPU per host**, passed through to a Kubernetes worker
- **Nutanix Kubernetes Platform (NKP) 2.17** running Kubernetes 1.34, with CPU workers and a dedicated GPU node pool
- **Nutanix Enterprise AI 2.7** on top, with Nutanix Files as the model store

The T4 is a lab-grade card, not on NAI's production-validated GPU list. That is part of the point. With 16 GB of GPU memory you size the model to the card, and the video shows that trade-off honestly.

## What the video covers

**1. The environment.** AHV hosts, the GPU, Prism Central, the NKP clusters and node pools, and the VMs and capacity the whole stack needs.

**2. GPU modes.** Explanation of how GPU are presented to workers - VGPU or passthrough mode. 

**2. A tour of the NAI console.** Models, endpoints. and Infrastructure, showing the NKP instances and GPU workers. 

**3. Deploying a private model.** I pick a model sized to the GPU, create an endpoint.

**4. Creating an endpoint.** In the Nutanix Agent Gateway UI, I create a unified endpoint adding a provider API,and show load balancing vs failback work.

**4. Add an addtional GPU worker.** From Kubernetes deploy and additional GPU worker .


## Read more

This video pairs with the posts in the series:

- [Adding a GPU Node to Your Nutanix Cluster](https://raoconnor.github.io/2026/11/29/adding-a-gpu-node-to-your-nutanix-cluster.html))
- [Data sovereignty and AI inference](SOVEREIGNTY_LINK). When public is fine and when it isn't.
- *What a public API really costs* (coming soon). The full cost comparison behind segment 7.




Tags: #NutanixStories #MCExperts #MCX #Nutanix #NutanixMCX #MulticloudExperts #MCX #GPUs #AI


