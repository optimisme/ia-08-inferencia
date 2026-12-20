# Machine

- Where: remote server
- Connection: ssh albert@localhost -p 2223
- Remote folder: ~/ia-08-inferencia, for the files that must run on the server

## Inventory

- OS / architecture: Fedora Linux 44 (Workstation Edition), x86_64 (`7.3.9-200.fc44.x86_64`)
- CPU: AMD Ryzen 9 5900X 12-Core (12 cores / 24 threads)
- RAM: 46 GiB total, 36 GiB available (948 MiB free; 8 GiB swap, 7 GiB free)
- GPU: NVIDIA GeForce RTX 4060 Ti 16GB, 16380 MiB VRAM (3622 MiB currently used), driver 620.85.02, CUDA 13.5 (discrete GPU, not unified memory)
- Disk: `/` and `/home` on `/dev/nvme1n1p3`, 1.9T size, 712G available (62% used)
- Docker: installed, version 29.10.1
- Docker Compose: installed, version 5.8.1 (`docker compose` and `docker-compose`)
- Running inference engines:
  - Ollama 0.20.6 on port 11434 (no model currently loaded; installed models: qwen3.6:27b, qwen3.5:27b, qwen3.5:latest, qwen3.5:9b, gemma4:latest)
  - llama.cpp server (`ghcr.io/ggml-org/llama.cpp:server-v1.2.0`) in Docker container `lfm3`, port 127.0.0.1:8080, serving LiquidAI/LFM3-1.7B-GGUF
- Other listening ports: 22 (SSH), 3389 (RDP), 5900 (VNC), 8765 (uvicorn app), 8080, 11434; other Docker projects exist but are stopped (`seedvr2`, `stereocrafter`, `strata-qwen4`)

## Proposal

- Engine and version: llama.cpp v1.2.0, official CPU-only Docker image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0` (no GPU flags, CPU only)
- Model: LiquidAI/LFM3-1.7B-GGUF (`LFM3-1.7B-Q4_K_M.gguf`, 1,099,627,808 bytes / 1.02 GiB)
- Quantization: Q4_K_M
- Context: 32768 tokens (32k)
- Users at once: 1 (single slot)
- Port: 8000, mapped 8000:8000 (host port is currently free)
- Deployment: Docker on the Linux server (not installed directly on the system)
- Reasoning: disabled (`--reasoning-budget 0`)
- Sampling parameters: temperature 0.1, top_k 50, repeat_penalty 1.1
- Memory budget:
  - Model weights: 1.02 GiB (1.10 GB)
  - KV cache at 32k context (fp16, ~12 KB/token): ~0.37 GiB (~0.4 GB)
  - Runtime overhead and safety margin: ~1.0 GiB (~1.1 GB)
  - Total estimated: ~2.4 GiB (~2.6 GB)
  - Available RAM in Inventory: 36 GiB (35.3 GiB currently available) — fits comfortably; running servers are left untouched
- Disk: 1.10 GB needed for the model; 712 GB free — fits

## Deployed

- Date: 2026-12-20
- Engine and version: llama.cpp v1.2.0 (`ghcr.io/ggml-org/llama.cpp:server-v1.2.0`), CPU only
- Model returned by `/v1/models`: `LiquidAI/LFM3-1.7B-GGUF`
- Port: 8000 (`127.0.0.1:8000` only)
- API key required: no
- Test request tokens per second: 13.01 tokens/s (64 completion tokens; prompt eval 73.92 tokens/s)
