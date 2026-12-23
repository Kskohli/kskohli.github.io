---
kind: lab
title: Running Apple Silicon GPU Workloads in a Hybrid Kubernetes Homelab
date: 2026-12-23
problem: Enabling Apple Silicon GPU acceleration in an existing VMware-based Kubernetes cluster while resolving cross-node networking issues.
solution: Integrated an ARM64 Lima worker using Krunkit and Vulkan, corrected Calico IP autodetection, and successfully deployed Qwen GPU inference.
tags:
  - Kubernetes
  - VMware ESXi
  - Apple Silicon
  - M4 Max
  - Lima
  - Krunkit
  - Vulkan
  - Calico
  - Containerd
  - llama.cpp
  - AI Inference
video: TpwHmjFCE6Q
draft: false
---

## Objective

As part of my ongoing experiments at TheLabNUC, I wanted to explore how the GPU available in my Mac Studio M4 Max could be utilized within my existing VMware-based Kubernetes environment.

The experiment focused on two objectives:

- Running a GPU-accelerated Qwen language model within Kubernetes.
- Exploring GPU-accelerated graphics and browser-based gaming workloads.

## Lab Architecture

The Kubernetes cluster combines AMD64 and ARM64 nodes running across different virtualization platforms.

![Lab Topology](/casebook/images/01-homelab-topology.png)

| Node | Platform | Architecture | Role |
| --- | --- | --- | --- |
| master-45 | VMware ESXi | AMD64 | Control plane |
| worker-46 | VMware ESXi | AMD64 | Worker |
| lima-worker6-mac | Mac Studio M4 Max | ARM64 | GPU worker |

**Technology stack:**

- Kubernetes v1.30.14
- Ubuntu 26.04.1 LTS
- Containerd
- Calico v3.30.3
- VMware ESXi
- Lima / Krunkit
- Mesa Venus 25.3.6
- Vulkan 1.2
- OPNsense

## Implementation

### 1. Integrating Apple Silicon with Kubernetes

I deployed an ARM64 Ubuntu virtual machine using Lima and the Krunkit virtualization backend on macOS.

After installing the Kubernetes prerequisites, IPv4 forwarding was enabled:

```plain
sysctl -w net.ipv4.ip_forward=1
```

The kubelet was configured to use the routable Lima network interface:

```plain
KUBELET_EXTRA_ARGS="--node-ip=10.10.10.79"
```

A join command was generated from the existing Kubernetes control plane.

```plain
kubeadm token create --print-join-command
```

This successfully extended the VMware-based Kubernetes cluster with an Apple Silicon worker.

### 2. Troubleshooting container runtime and networking

During deployment, several system containers experienced unexpected restarts. Investigation identified a cgroup driver mismatch between kubelet and containerd.

![](/casebook/images/02-calico-vxlan-triage.png)

The recommended configuration was to use the systemd cgroup driver consistently across both components.

Another challenge was the failure of DNS resolution and cross-node pod communication.

The following commands helped isolate the issue:

```plain
ip route
ip -d link show vxlan.calico
bridge fdb show dev vxlan.calico
```

Calico had incorrectly selected the local nerdctl bridge address, `10.4.0.1`, instead of the routable Lima interface, `10.10.10.79`.

The issue was resolved by configuring Calico IP autodetection to use Kubernetes NodeInternalIP.

```plain
kubectl patch installation default --type=merge \
-p '{"spec":{"calicoNetwork":{"nodeAddressAutodetectionV4":{"firstFound":null,"interface":null,"skipInterface":null,"canReach":null,"cidrs":null,"kubernetes":"NodeInternalIP"}}}}'
```

Cross-node pod connectivity and DNS resolution were successfully restored.

### 3. Running Qwen with Apple M4 Max GPU acceleration

![](/casebook/images/03-gpu-workload-hosting.png)

GPU availability was verified inside the Lima virtual machine.

```plain
ls -l /dev/dri/
```

The Apple GPU was exposed through `/dev/dri/renderD128`.

Using the Fedora Vulkan container developed by unsuman, I compiled llama.cpp with Vulkan support and built a custom container image.

```plain
nerdctl -n k8s.io build -t llama-vulkan:1.0 .
```

GPU detection was validated inside the container.

```plain
nerdctl -n k8s.io run --rm \
  --device /dev/dri/renderD128 \
  llama-vulkan:1.0 \
  llama-cli --list-devices
```

The detected device was:

```plain
Virtio-GPU Venus (Apple M4 Max)
```

I deployed Qwen 3.5 4B using its quantized GGUF model, with Kubernetes node selectors ensuring that the pod was scheduled on the ARM64 GPU worker.

The application was successfully made available through a Kubernetes NodePort service, providing local AI inference and a browser-based chat interface.

### 4. Exploring GPU-accelerated gaming

After successfully deploying Qwen, I explored running graphical applications on the same GPU.

The initial implementation used Vulkan, Xvfb and noVNC to stream graphics to a web browser.

However, testing revealed several limitations in the virtualized GPU driver:

- Missing Vulkan swapchain support.
- Missing nullDescriptor functionality required by Zink.
- Unavailable hardware-accelerated OpenGL through Xvfb.
- Software-rendering fallback through llvmpipe.

To overcome these limitations, I designed an alternative prototype called Venus Maze, based on native offscreen Vulkan rendering.

The proposed architecture renders graphics inside a Kubernetes pod, reads back the framebuffer and streams the generated images to a browser.

The prototype includes triangle rendering, a rotating cube and an interactive 3D maze. 

![](/casebook/images/Screenshot%202026-12-23%20at%202.55.16%20PM.png)

Both the QWEN Model and Maze Game are running inside a pod.

![](/casebook/images/Screenshot%202026-12-23%20at%202.58.45%20PM.png "Maze Game Running in a Pod")

Key Learnings

- Kubernetes can operate across heterogeneous AMD64 and ARM64 infrastructure.
- Apple Silicon GPUs can be exposed to Linux containers using Virtio-GPU and Mesa Venus.
- GPU-accelerated AI inference does not necessarily require NVIDIA hardware.
- Correct CNI interface autodetection is critical in multi-interface environments.
- Vulkan compute support does not guarantee complete graphics presentation support.

## Outcome

The experiment successfully demonstrated GPU-accelerated Qwen inference within a Kubernetes cluster spanning VMware ESXi and Apple Silicon infrastructure.

The next phase is to validate native offscreen Vulkan graphics rendering and investigate concurrent AI and gaming workloads sharing the same physical GPU.

## References and Credits

- [Lima](https://lima-vm.io/)
- [Krunkit](https://github.com/libkrun/krunkit)
- [libkrun](https://github.com/libkrun/libkrun)
- [unsuman — Fedora Vulkan llama.cpp container](https://github.com/unsuman/fedora-vgpu-llama)
- [Sergio López — Enabling containers to access GPUs on macOS](https://sinrega.org/2024-03-06-enabling-containers-gpu-macos/)
- [Mesa Venus](https://docs.mesa3d.org/drivers/venus.html)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Qwen](https://github.com/QwenLM)
- [Calico IP autodetection](https://docs.tigera.io/calico/latest/networking/ipam/ip-autodetection)
- [Kubernetes](https://kubernetes.io/)
- [Khronos Vulkan](https://registry.khronos.org/vulkan/)
- [noVNC](https://github.com/novnc/noVNC)

Special thanks to the open-source communities behind Lima, Krunkit, Mesa and llama.cpp for making this experiment possible.

The Venus Maze prototype was developed with AI assistance and is pending hardware validation. Both GPU deployments are experimental homelab workloads, not production-grade configurations.
