<p>
  <a href="https://raw.githubusercontent.com/puretensor/puretensor/refs/heads/main/dataphile-banner-light.png?v=3#gh-light-mode-only"><img src="https://raw.githubusercontent.com/puretensor/puretensor/refs/heads/main/dataphile-banner-light.png?v=3#gh-light-mode-only" alt="DataPhile fleet. Four Blackwell GPUs on TensorCore and two on fox0 provide 576 GB of GPU memory. fox1 runs CPU jobs. Ceph provides 173 TiB raw storage across four hosts, and K3s spans 17 nodes." width="100%"></a>
  <a href="https://raw.githubusercontent.com/puretensor/puretensor/refs/heads/main/dataphile-banner.png?v=3#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/puretensor/puretensor/refs/heads/main/dataphile-banner.png?v=3#gh-dark-mode-only" alt="DataPhile fleet. Four Blackwell GPUs on TensorCore and two on fox0 provide 576 GB of GPU memory. fox1 runs CPU jobs. Ceph provides 173 TiB raw storage across four hosts, and K3s spans 17 nodes." width="100%"></a>
</p>

I build and run the compute behind PureTensor, where we quantize open models and serve them.

## The rig

My six NVIDIA RTX PRO 6000 Blackwell GPUs are split across two hosts. Each card has 96 GB of VRAM, for 576 GB across the fleet. A 400 GbE link connects TensorCore and fox0.

| Node | CPU and system RAM | Compute role |
| --- | --- | --- |
| **TensorCore** | 32-core AMD Ryzen Threadripper PRO 9975WX · 512 GB | 4× RTX PRO 6000 Blackwell Max-Q Workstation Edition · 384 GB VRAM |
| **fox0** | 32-core AMD Ryzen Threadripper 7970X · 256 GB | 2× RTX PRO 6000 Blackwell Workstation Edition · 192 GB VRAM |
| **fox1** | 64-core AMD EPYC 7713 · 512 GB | CPU worker for Ray jobs and K3s workloads |

**Ceph** runs on four storage hosts (arx1–arx4). Their 20 OSDs provide about 173 TiB of raw capacity. CephFS provides shared files and RBD provides block volumes.

**K3s** spans 17 of the fleet’s 20 hosts. Three nodes (mon1–mon3) run the control plane. The 14 workers are TensorCore, fox0, fox1, the four Ceph hosts, six X11 nodes (x11-0 through x11-5), and coldiron. The wider fleet also includes a remote host and two cloud web servers.

Ray distributes compute jobs across the fleet, and vLLM serves models.

## What I publish

The company's 4-bit NVFP4 builds of open models live at [PureTensorAI on Hugging Face](https://huggingface.co/PureTensorAI), and its code and inference recipes at [github.com/PureTensorAI](https://github.com/PureTensorAI). Each build is made from the model authors' official BF16 weights and benchmarked against BF16.

## Elsewhere

X: [@dataphil3](https://x.com/dataphil3) · Hugging Face: [puretensor](https://huggingface.co/puretensor)
