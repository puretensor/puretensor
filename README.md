<img src="./dataphile-workbench-v2.png" width="100%" alt="A lamp lights an electronics workbench with an oscilloscope, circuit boards and open notebooks.">

I’m **Heimir Helgason**, founder of [PureTensor](https://github.com/PureTensorAI). I build [pureWRIGHT](https://puretensor.ai/#system), the agents we use to run the company. I work on what they remember between jobs. When a fault returns, can the agent find the last fix and check that it still works?

## Field notes

**[When two memories disagree](https://puretensor.ai/blog/memory-layer-with-external-anchors)**\
Sorting passages by date and giving corrections priority raised LongMemEval-S accuracy from 67.4% to 72.8%.

**[What a click misses](https://puretensor.ai/blog/click-accuracy-picks-the-wrong-browser-agent)**\
One model hit 93.1% of its click targets. On 39 real browser tasks, it finished last.

**[One fault, many fingerprints](https://puretensor.ai/blog/immune-system-reflex-arc)**\
Invisible Unicode characters gave a single failed image pull more than 70 distinct signatures.

## On the workbench

- **[cu-local](https://github.com/puretensor/cu-local)** runs Codex Computer Use on your Mac with a model you host.
- **[pTask](https://github.com/PureTensorAI/ptask)** gives people and agents a shared task list. A task with an unchecked requirement stays open.
- **[TensorCore](https://tc.puretensor.ai/)** is my four-GPU workstation. Take it apart in 3D.

<details>
<summary><b>Inside the fleet</b></summary>

A 400 GbE link connects TensorCore and fox0. Together they run six NVIDIA RTX PRO 6000 Blackwell GPUs with 576 GB of VRAM.

- **TensorCore** · 4× Max-Q cards, 384 GB VRAM. 32-core Threadripper PRO 9975WX with 512 GB RAM.
- **fox0** · 2× Workstation Edition cards, 192 GB VRAM. 32-core Threadripper 7970X with 256 GB RAM.
- **fox1** · 64-core EPYC 7713 with 512 GB RAM for CPU workloads.

**Ceph** provides 173 TiB of raw storage across four hosts and 20 OSDs. CephFS serves shared files and RBD provides block volumes.

**K3s** runs on three control plane nodes and 14 workers. Ray distributes jobs across the fleet, and vLLM serves models.

</details>

---

[Lab](https://puretensor.ai/lab) · [Hugging Face](https://huggingface.co/puretensor) · [@dataphil3](https://x.com/dataphil3)
