# KubeCTL Ltd — Enterprise Bare-Metal Kubernetes & KubeVirt Engineering

We design, migrate, and operate zero-lock-in **Bare-Metal Kubernetes**, **KubeVirt**, **Rook-Ceph**, and **Cilium / MetalLB BGP** platforms for enterprises exiting VMware vSphere / Broadcom VCF — backed by 24/7 Principal SRE SLAs.

- **Website & Architecture Blueprints:** [https://kubectl.ltd](https://kubectl.ltd)
- **Open-Source CLI Suite:** [https://kubectl.ltd/open-source.html](https://kubectl.ltd/open-source.html)
- **Interactive 512-Core TCO Calculator:** [https://kubectl.ltd/calculator.html](https://kubectl.ltd/calculator.html)

---

## Zero-Agent Open-Source `kubectl` Plugins

All tools are single-binary Go CLIs licensed under **Apache-2.0** requiring zero cluster DaemonSets or Prometheus dependencies:

```bash
brew tap kubectl-ltd/tap
brew install kubectl-ltd/tap/kubectl-gw-trace
```

| Repository | CLI Subcommand | Capabilities |
| :--- | :--- | :--- |
| [**`kubectl-gw-trace`**](https://github.com/kubectl-ltd/kubectl-gw-trace) | `kubectl gw-trace` | End-to-end **Kubernetes Gateway API** (`GatewayClass` -> `Gateway` -> `HTTPRoute` / `GRPCRoute` -> `ReferenceGrant`) & **MetalLB / Cilium LoadBalancer** `<pending>` VIP diagnostics |
| [**`kubectl-cpu-pin`**](https://github.com/kubectl-ltd/kubectl-cpu-pin) | `kubectl cpu-pin` | Live Kubelet `/proxy/configz` **Static CPUManager**, `single-numa-node` TopologyManager, `1Gi` HugePages, and cAdvisor CFS CPU throttling audit |
| [**`kubectl-vm-ready`**](https://github.com/kubectl-ltd/kubectl-vm-ready) | `kubectl vm-ready` | Bare-metal preflight check for **KubeVirt & VMware migrations** (`/dev/kvm`, HugePages, CPUManager, RWX live-migration StorageClasses) |
| [**`kubectl-throttled`**](https://github.com/kubectl-ltd/kubectl-throttled) | `kubectl throttled` | Cluster-wide incident audit combining `Pending` scheduler reasons, `OOMKilled` container limits, and cAdvisor CFS CPU throttling |
| [**`kubectl-hw-doctor`**](https://github.com/kubectl-ltd/kubectl-hw-doctor) | `kubectl hw-doctor` | Bare-metal NUMA alignment + **NVIDIA GPU** (`Pending` jobs, NVML version mismatch, Xid hardware fault) inspector |
| [**`homebrew-tap`**](https://github.com/kubectl-ltd/homebrew-tap) | `brew tap kubectl-ltd/tap` | Official macOS & Linux Homebrew formulas for all KubeCTL Ltd CLI tools |

---

## Production Engineering Guides

- [VMware to Bare-Metal Kubernetes Migration Guide (2026)](https://kubectl.ltd/vmware-to-kubernetes-migration-guide.html)
- [OpenShift Virtualization vs. Bare-Metal KubeVirt: 3-Year TCO & Lock-In](https://kubectl.ltd/openshift-virtualization-vs-kubevirt-bare-metal.html)
- [KubeVirt vs. Proxmox VE vs. VMware VCF Benchmark](https://kubectl.ltd/kubevirt-vs-proxmox-vs-vmware.html)
- [Migrating Off Ingress-NGINX to Kubernetes Gateway API](https://kubectl.ltd/ingress-nginx-to-kubernetes-gateway-api-migration-guide.html)
- [Bare-Metal Kubernetes LoadBalancer: MetalLB L2, BGP & Cilium LB-IPAM](https://kubectl.ltd/bare-metal-kubernetes-loadbalancer-metallb-bgp.html)
- [Kubernetes CPU Pinning, IRQ Isolation & Sub-10μs Tuning](https://kubectl.ltd/kubernetes-cpu-pinning-irq-isolation-low-latency.html)
- [Kubernetes GPU Sharing, MIG, Time-Slicing & Troubleshooting](https://kubectl.ltd/kubernetes-gpu-sharing-troubleshooting-guide.html)
