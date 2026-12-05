# Local AI Workstation

I'm repurposing my 2019 computer hardware into a local AI server to test how efficiently older hardware can run newer models.

**Status:** in progress. The machine doesn't boot right now (its old boot drive is gone), and the new GPU is on the way.

## Background

I originally built this machine in 2019 as a Hackintosh music workstation to run my Universal Audio Apollo interface over Thunderbolt, back before USB-C support was available. Now it gets a second life as an AI server.

## Hardware

| Part | What's in it |
|---|---|
| CPU | Intel Core i9-9900KS (8 cores / 16 threads, Intel UHD 630 graphics) |
| Motherboard | Gigabyte Z390 DESIGNARE (Thunderbolt 3, two M.2 slots) |
| Cooler | Noctua NH-D15 |
| RAM | 64 GB, Corsair Vengeance, dual-channel |
| GPU (new) | MSI GeForce RTX 4060 Ti Ventus 3X 16G OC (16 GB VRAM) |
| GPU (old, coming out) | XFX RX 5700 DD Ultra 8 GB (2019) |
| Power supply | EVGA 750 GQ, 750 W 80+ Gold, modular |
| Storage | 6x Samsung EVO SATA SSDs, plus a Seagate BarraCuda Q5 500 GB NVMe planned as the boot drive |
| Case | ATX mid-tower |

The only new part is the GPU. I picked the 4060 Ti 16 GB over an RTX 4070 because VRAM matters more than raw speed for running larger models locally.

## Software plan

- **OS:** Ubuntu 24.04 LTS with the NVIDIA proprietary driver
- **Model runtime:** [Ollama](https://ollama.com), with Open WebUI as the chat front end (llama.cpp and LM Studio as alternatives)
- **Models:** quantized 14B to 32B models, such as Llama, Qwen and Phi

## What I'm testing

- How fast newer models run on a 2019 CPU and motherboard, first on the CPU alone and then with the GPU
- Which model sizes and quantizations fit in 16 GB of VRAM and still run at a usable speed
- Power draw compared with performance
- Whether reusing older hardware is a practical way to run AI locally

## Build log

- [ ] Remove the old RX 5700 and run on the CPU's integrated graphics
- [ ] Install the NVMe boot drive (check which SATA ports it disables)
- [ ] Install Ubuntu 24.04 LTS
- [ ] Install Ollama and benchmark models on the CPU only
- [ ] Install the RTX 4060 Ti (check the card fits the case, about 310 mm)
- [ ] Install the NVIDIA driver, confirm with `nvidia-smi` and `ollama ps`
- [ ] Set up Open WebUI
- [ ] Benchmark models on the GPU and post the results here

Built with help from Grok.
