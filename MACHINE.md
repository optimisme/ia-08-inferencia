# Machine

- Where: remote server
- Connection: ssh albert@localhost -p 2223
- Remote folder: ~/ia-08-inferencia, for the files that must run on the server

## Inventory

- OS: Fedora Linux 44 (Workstation Edition), kernel 7.3.9-200.fc44.x86_64
- Architecture: x86_64
- CPU: AMD Ryzen 9 5900X, 12 cores / 24 threads
- RAM: 46 GiB total, 39 GiB available (2.9 GiB free, 36 GiB buff/cache); swap 8 GiB (7 GiB free)
- GPU: NVIDIA GeForce RTX 4060 Ti 16 GB (AD106), dedicated VRAM 16380 MiB, driver 620.85.02; ~3.2 GiB VRAM in use by desktop processes, 0% utilization
- Disk: / on /dev/nvme1n1p3, 1.9 TB total, 1.2 TB used, 713 GB free (62% used)
- Docker: installed (Docker 29.10.1, service active); Docker Compose 5.8.1 (standalone + plugin); Podman 5.8.11 also installed
- Inference engines:
  - Ollama: installed at /usr/local/bin/ollama, running as systemd service (ollama.service, active), listening on port 11434 (all interfaces)
  - Ollama models: qwen3.6:27b (17 GB), gemma4:latest (9.6 GB), qwen3.5:latest / qwen3.5:9b (6.6 GB), qwen3.5:27b (17 GB)
  - No other inference engines found (no vLLM, llama.cpp, TGI, etc.)
- Other listening ports: SSH 22, uvicorn Python app on 8765 (0.0.0.0), CUPS 631 (localhost), RDP 3389, VNC 5900 (gnome-remote-desktop)

## Proposal

- Engine: llama.cpp v1.2.0 (latest release, 2026-12-16), official Docker CPU image `ghcr.io/ggml-org/llama.cpp:server` (linux/amd64). LFM3 support requires b11960/v0.8.0 or newer, so v1.2.0 is fine.
- Model: LFM3-1.7B (Liquid AI), GGUF file `LFM3-1.7B-Q4_K_M.gguf` from `LiquidAI/LFM3-1.7B-GGUF` on Hugging Face — 1,099,627,808 bytes (~1.02 GiB)
- Quantization: Q4_K_M
- Context: 32768 tokens (32k), 1 user at once
- Port: 8080 (free; Ollama keeps 11434 and is not touched)
- Deployment: Docker (CPU only, no GPU layers; the RTX 4060 Ti is not used)
- Reasoning: disabled (LFM3 chat template `enable_thinking=false` / `--reasoning-format none`)
- Sampling parameters (manufacturer-recommended): temperature 0.1, top_k 50, repeat_penalty 1.1
- Memory budget (must fit in currently available RAM, ~37 GiB, with Ollama running and untouched):
  - Weights (Q4_K_M): ~1.02 GiB
  - KV cache @ 32k, 1 user: LFM3 is hybrid — 6 full-attention layers (4 KV heads × 128 head_dim, f16) ≈ 384 MiB; 5 sliding-window layers (window 256) ≈ 3 MiB; 13 conv layers state ≈ negligible → ~0.4 GiB
  - Compute buffers + overhead margin: ~0.5 GiB
  - Total: ~2 GiB — fits comfortably in the ~37 GiB available
- Disk: model ~1.1 GB + Docker image ~1 GB; 713 GB free — plenty

## Deployed

- Date: 2026-12-20
- Engine: llama.cpp v1.2.0, official Docker image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0` (CPU only)
- Model: `LiquidAI/LFM3-1.7B-GGUF` (exact name returned by `/v1/models`; GGUF Q4_K_M, 1,728,801,600 parameters, 32768 context)
- Port: 8080, published on 127.0.0.1 only
- API key: no (llama.cpp server has none by default)
- Test request ("Write three sentences about the sea."): 12.75 tokens/sec generation (70 completion tokens, 5.68 s total)