# 🪐 AMD Strix Halo vLLM Deployment Guide

This project provides a specialized vLLM environment optimized for the AMD Strix Halo APU (GFX1151) with 128GB of unified memory.

## 🏗️ System Architecture

### Host Kernel Optimizations
The host Fedora system is tuned to allow the iGPU to address nearly the entire system RAM pool:
*   `amdgpu.gttsize=126976`: Maps 124 GiB to the Graphics Translation Table.
*   `ttm.pages_limit=32505856`: Pins up to 124 GiB in physical RAM.
*   `amd_iommu=off`: Recommended for a ~5-12% throughput gain on APU architectures.

### Container Environment
*   **Toolbox Name:** `vllm`
*   **Base Image:** `docker.io/kyuz0/vllm-therock-gfx1151:stable` (ROCm 7.2.3)
*   **Persistent Cache:** `~/.cache/huggingface` is mapped to the container to preserve model weights across refreshes.

---

## 🚀 Operational Workflows

### 1. Starting the API Server
The production server runs an OpenAI-compatible API on port 8000. 

**Standard Launch Command:**
```bash
toolbox run -c vllm vllm serve Qwen/Qwen2.5-Coder-7B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --gpu-memory-utilization 0.55 \
  --max-model-len 8192 \
  --disable-uvicorn-access-log
```

### 2. Adding or Switching Models
To run a different model, simply change the model string in the `vllm serve` command. vLLM will automatically fetch the weights from Hugging Face if they are not in the cache.

**Tuning Profiles:**
*   **8B Models (Chat/Agent):** `--gpu-memory-utilization 0.35 --max-model-len 16384`
*   **32B Models (Coding/Reasoning):** `--gpu-memory-utilization 0.70 --max-model-len 8192`
*   **70B Models (Quantized/AWQ):** `--gpu-memory-utilization 0.85 --max-model-len 4096`

### 3. Running Benchmarks
Performance should be verified whenever the kernel or container image is updated.

**Throughput Test:**
```bash
toolbox run -c vllm python3 /opt/vllm/vllm/benchmarks/throughput.py \
  --model Qwen/Qwen2.5-Coder-7B-Instruct \
  --dataset ~/ShareGPT_V3_unfiltered_cleaned_split.json \
  --num-prompts 50 \
  --gpu-memory-utilization 0.40 \
  --max-model-len 4096
```

---

## 🔗 Integration Points

### VS Code (Continue Extension)
The configuration is stored at `~/.continue/config.yaml`. It is optimized for the local Strix Halo backend with `useLegacyCompletionsEndpoint: false` and a `contextLength` of 8192.

### Remote Access (SillyTavern)
The server binds to `0.0.0.0`, making it accessible over Tailscale.
*   **Tailscale IP:** `100.69.251.102`
*   **Endpoint:** `http://100.69.251.102:8000/v1`

---

## 🛠️ Maintenance
To update the underlying ROCm layers or vLLM version while keeping host optimizations intact, use the refresh script:
```bash
bash ~/amd-strix-halo-vllm-toolboxes/refresh_toolbox.sh
```
*Note: This script has been modified to enforce the `:stable` channel.*
