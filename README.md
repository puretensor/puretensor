<p>
  <a href="https://raw.githubusercontent.com/puretensor/puretensor/main/dataphile-banner-light.png?v=2#gh-light-mode-only"><img src="https://raw.githubusercontent.com/puretensor/puretensor/main/dataphile-banner-light.png?v=2#gh-light-mode-only" alt="DataPhile. I build and run the compute behind PureTensor. Six RTX PRO 6000 Blackwell GPUs, 96 GB each, 576 GB in all; 20 nodes on a 200 GbE fabric." width="100%"></a>
  <a href="https://raw.githubusercontent.com/puretensor/puretensor/main/dataphile-banner.png?v=2#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/puretensor/puretensor/main/dataphile-banner.png?v=2#gh-dark-mode-only" alt="DataPhile. I build and run the compute behind PureTensor. Six RTX PRO 6000 Blackwell GPUs, 96 GB each, 576 GB in all; 20 nodes on a 200 GbE fabric." width="100%"></a>
</p>

I build and run the compute behind PureTensor, where we quantize open models and serve them.

## The rig

- 20 nodes
- 6x NVIDIA RTX PRO 6000 Blackwell, 96 GB each: 576 GB of GPU memory
- AMD Ryzen Threadripper Zen 5 (9000 series) workstation with 512 GB of memory
- 200 GbE fabric between the compute nodes, and a 400 GbE link between the two GPU servers
- Ceph for bulk storage
- Ray to spread work across the nodes, vLLM to serve models

## What I publish

The company's 4-bit NVFP4 builds of open models live at [PureTensorAI on Hugging Face](https://huggingface.co/PureTensorAI), and its code and inference recipes at [github.com/PureTensorAI](https://github.com/PureTensorAI). Each build is made from the model authors' official BF16 weights and benchmarked against BF16.

## Elsewhere

X: [@dataphil3](https://x.com/dataphil3) · Hugging Face: [puretensor](https://huggingface.co/puretensor)
