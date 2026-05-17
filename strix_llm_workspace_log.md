# 🪐 AMD Strix Halo vLLM Toolbox - Quick Reference

## 🚀 Accessing the Environment
To enter the specialized container environment manually, run this command in your terminal:
$ toolbox enter vllm

## 🤖 Starting the API Server
The production server is launched from the host using optimized unified memory parameters:
$ toolbox run -c vllm vllm serve Qwen/Qwen2.5-Coder-7B-Instruct --host 0.0.0.0 --port 8000 --gpu-memory-utilization 0.55 --max-model-len 8192 --disable-uvicorn-access-log

Access the unified OpenAI-compatible endpoints at:
- Local Traffic: http://localhost:8000/v1
- Chat completions path: http://localhost:8000/v1/chat/completions

### 🛠️ Troubleshooting & Crash Logging
To track and audit service crashes, initialization failures, or OOM faults, pipe the runtime output directly into a host log file:
```bash
$ toolbox run -c vllm vllm serve google/gemma-4-E4B-it [FLAGS] >> ~/vllm_runtime.log 2>&1
```
*Note: If the model experiences a kernel panic or an OOM fault, the error trace will be persistently captured inside `~/vllm_runtime.log` for diagnostic review.*

## 📂 Data & Models
Your models are persistently cached on your host filesystem and survive container refreshes:
- Hugging Face Cache: ~/.cache/huggingface/

## 🛠️ Model Experimentation & Hot-Swapping
To experiment with or test different models, substitute the `--model` string in the serve command. vLLM will automatically query, fetch, and run the new weights.

### Approved Hardware Tuning Profiles:
- **Ultra-Low Latency Agent (e.g., google/gemma-4-E4B-it):**
  Flags: `--gpu-memory-utilization 0.25 --max-model-len 32768`
- **Fast / Long-Context Agent (e.g., NousResearch/Hermes-3-Llama-3.1-8B):**
  Flags: `--gpu-memory-utilization 0.35 --max-model-len 16384`
- **High-Concurrency MoE (AWQ Quantized) (e.g., cyankiwi/google_gemma-4-26B-A4B-it-AWQ):**
  Flags: `--gpu-memory-utilization 0.65 --max-model-len 32768 --quantization awq`
- **Heavyweight Reasoning / Coding (e.g., Qwen/Qwen2.5-Coder-32B-Instruct):**
  Flags: `--gpu-memory-utilization 0.70 --max-model-len 8192`
- Maximum Scale (e.g., solidrust/Meta-Llama-3.1-70B-Instruct-AWQ):
  Flags: `--gpu-memory-utilization 0.85 --max-model-len 4096`

## 🧪 Verification & Testing
Execute these `curl` commands to baseline performance after launching a model:
```bash
# Chat Completion Test (Replace model name as needed)
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/gemma-4-E4B-it",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 50
  }'
```

## 📊 Empirical Hardware Benchmarks (Gemma 4 Lineup)

| Model Name | Active Parameters | Context Length | Throughput (TPS) | Peak Allocation Footprint |
| :--- | :--- | :--- | :--- | :--- |
| **Gemma 4 E4B Instruct** | `--gpu-memory-utilization 0.95` | 131,072 | ~177 (Total) / ~93 (Output) | TTFT: ~1.7s |
| **Gemma 4 26B A4B MoE** | `--gpu-memory-utilization 0.85` | 4,096 | ~361 (Total) / ~40 (Output) | ~50.0 GiB (Model) + ~43.0 GiB (KV) |

*Note: Benchmarks executed using vLLM internal throughput utilities on Strix Halo RDNA 3.5 Unified Memory.*

## 📋 System Architecture Details
Image Target: docker.io/kyuz0/vllm-therock-gfx1151:stable
Active Host Optimization Matrix:
  * amd_iommu=off (Disables IOMMU translation for a 5-12% throughput gain)
  * amdgpu.gttsize=126976 (Maps 124 GiB addressable memory tables to the iGPU)
  * ttm.pages_limit=32505856 (Pins up to 124 GiB of memory pages in physical RAM)
