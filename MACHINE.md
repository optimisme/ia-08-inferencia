# Machine

- Where: remote server
- Connection: ssh albert@localhost -p 2223
- Remote folder: ~/ia-08-inferencia, for the files that must run on the server

## Inventory

- OS: Fedora Linux 44 (Workstation Edition), x86_64
- CPU: AMD Ryzen 9 5900X 12-Core Processor, 12 cores / 24 threads
- RAM: 46.95 GiB total, 43.95 GiB available (50407682048 bytes total, 47186956288 bytes available)
- GPU: NVIDIA GeForce RTX 4060 Ti, 16380 MiB VRAM (15715 MiB free), driver 620.85.02, CUDA UMD 13.5; dedicated VRAM (not unified memory)
- Disk: /dev/nvme1n1p3, 1.9T total, 711G free (62% used)
- Docker: 29.10.1; Docker Compose: v5.8.1
- Inference engines:
  - Ollama installed and running via systemd (`ollama.service`), listening on port 11434; no models currently loaded; installed models: qwen3.6:27b, gemma4:latest, qwen3.5:latest, qwen3.5:9b, qwen3.5:27b
  - Docker containers (all stopped/exited): `strata-qwen4` (ghcr.io/niko1221/strata:0.2.34-cuda13), `seedvr2` (local/seedvr2:3b-fp8-cu128), `stereocrafter` (local/stereocrafter:experimental-cu128)
  - Docker image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0` present; no llama.cpp server running
- Other running service: Python uvicorn app on port 8765 (`IETI-ClassifyImagesAI/API`), unrelated to the inference engines listed above

## Proposal

- Engine and version: llama.cpp v1.2.0 (latest release, 2026-12-16), official CPU-only Docker image `ghcr.io/ggml-org/llama.cpp:server`
- Model: LiquidAI/LFM3-1.7B-GGUF (`LFM3-1.7B-Q4_K_M.gguf`)
- Quantization: Q4_K_M
- Context: 32768 tokens (32k)
- Users at once: 1 (`--parallel 1`)
- Port: 8000 on the machine and 8000 inside the container (`-p 8000:8000`, `--port 8000`); currently free
- Deployment: with Docker on the remote Linux machine, CPU-only (no GPU passthrough, no CUDA/Vulkan image, CPU backend only)
- Sampling parameters: temperature 0.1, top_k 50, repeat_penalty 1.1 (`--temp 0.1 --top-k 50 --repeat-penalty 1.1`)
- Reasoning disabled at the model/template level, not merely hidden: `--reasoning off` makes the LFM3 chat template emit `<think></think>` in the generation prompt, and `--reasoning-budget 0` prevents any thinking tokens (equivalent to `enable_thinking: false`)
- Memory calculation:
  - Model weights: 1,099,627,808 bytes = 1.024 GiB (1.1 GB)
  - KV cache: LFM3-1.7B has 24 layers, of which 6 are full attention, 5 are sliding-window attention (window 256) and 13 are conv layers; 4 KV heads, head_dim 128. At f16 cache (2 bytes), 2 (K+V) x 4 x 128 x 2 = 2 KiB per token per attention layer.
    - Full attention: 6 layers x 32768 tokens x 2 KiB = 384 MiB
    - Sliding attention: 5 layers x 256 tokens x 2 KiB = 2.5 MiB (conservative upper bound if full context allocated: 320 MiB)
    - Conv state: under 1 MiB
    - Worst-case KV cache (full context for all 11 attention layers): ~704 MiB (~0.69 GiB)
  - Margin for compute buffers and runtime overhead: ~0.5-1 GiB
  - Total worst-case RAM: 1.024 + 0.69 + 1 = ~2.7 GiB, against 43.95 GiB available RAM (plenty of headroom)
  - Disk: model ~1.1 GB plus the llama.cpp CPU Docker image; 711 GB free, so it fits easily
  - No conflict with running services: port 8000 is free, and the running Ollama server (port 11434) has no models loaded and is left untouched

## Deployed

- Date: 2026-12-21
- Engine and version: llama.cpp v1.2.0 (official CPU-only Docker image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0`)
- Model (`/v1/models` name): LiquidAI/LFM3-1.7B-GGUF
- Port: 8000 (host `127.0.0.1:8000`)
- API key required: no
- Test prompt: "Write three sentences about the sea."
- Throughput: 13.36 tokens/second (68 predicted tokens in 5013.714 ms, `timings.predicted_per_second`)
- Reasoning: disabled and not present in the response (no `<think>` block and no `reasoning_content` field)
