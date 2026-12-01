<div align="center">

# MotionAPI

[![Version](https://img.shields.io/github/v/release/ma-jiale/MotionAPI?include_prereleases&label=version)](https://github.com/ma-jiale/MotionAPI/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

MotionAPI is a self-hosted backend service that exposes standardized REST APIs for local image and video generation models, with priority support for **Minimax H3** and **Pika H3**. Packaged for GPU-accelerated **Docker** deployment, it wraps local model inference behind uniform, OpenAI-compatible image endpoints and asynchronous video task interfaces—making local generative models easy to plug into node-based canvases, scripts, and production pipelines.

> **Status:** MotionAPI is currently in early development. The deployment commands and specifications below outline the target v0.1 release architecture.

<!-- TODO: Add an architecture diagram or API preview at docs/preview.png and uncomment the line below -->
<!-- ![MotionAPI Architecture Overview](docs/preview.png) -->

## Features

- **Standardized Image & Video Endpoints**: Exposes consistent HTTP APIs (including OpenAI-compatible `/v1/images/generations` and `/v1/images/edits`, plus standardized async video task endpoints) so client apps never need model-specific glue code.
- **Priority Support for Minimax H3 & Pika H3**: Dedicated inference adapters tailored for local **Minimax H3** and **Pika H3** models, supporting text-to-image, reference-guided editing, text-to-video, and keyframe-to-video workflows.
- **Docker-First GPU Deployment**: Distributed as a ready-to-run container image with NVIDIA CUDA runtime support, persistent model weight mounts, and minimal host configuration.
- **Asynchronous Video Job Queue**: Handles long-running video synthesis via non-blocking task submission, status polling, and local artifact serving.
- **Extensible Model Adapter Layer**: Clean internal driver interface designed to add new open-weight image and video models without breaking downstream API compatibility.

## Roadmap

- [ ] Core API server with OpenAI-compatible image endpoints and async video task lifecycle
- [ ] **Minimax H3** local inference backend integration
- [ ] **Pika H3** local inference backend integration
- [ ] Official CUDA Docker image publishing via GitHub Container Registry (`ghcr.io`)
- [ ] VRAM management, model warm-up controls, and interactive Swagger docs (`/docs`)

## Quick Start (Docker)

### Prerequisites

- **Docker** (24.0+) with **NVIDIA Container Toolkit** configured for GPU acceleration
- Local model weights for **Minimax H3** and/or **Pika H3** downloaded on your host machine

### Run with Docker

```bash
docker run -d \
  --name motionapi \
  --gpus all \
  -p 8000:8000 \
  -v /path/to/models:/app/models \
  -v /path/to/outputs:/app/outputs \
  -e DEFAULT_MODEL=minimax-h3 \
  ghcr.io/ma-jiale/motionapi:latest
```

Once running, the API server is available at **[http://localhost:8000](http://localhost:8000)** and interactive OpenAPI documentation is served at **[http://localhost:8000/docs](http://localhost:8000/docs)**.

## Build from source

### 1. Clone the repository

```bash
git clone [https://github.com/ma-jiale/MotionAPI.git](https://github.com/ma-jiale/MotionAPI.git)
cd MotionAPI
cp .env.example .env
```

### 2. Build the Docker image locally

```bash
docker build -t motionapi:local .
docker run --gpus all -p 8000:8000 --env-file .env motionapi:local
```

### 3. Local Python development (without Docker)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

*(On Windows PowerShell, activate the virtual environment with `.\.venv\Scripts\Activate.ps1`.)*

## Support

MotionAPI is in its initial build phase, and feedback from early adopters helps shape model priority and API design:

- **Star this repository** to follow development progress and release updates.
- **Open an [Issue](https://github.com/ma-jiale/MotionAPI/issues)** to suggest API schemas, request additional local models, or report hardware/Docker environment issues.

## License

This project is licensed under the **[MIT License](LICENSE)** — see the [LICENSE](LICENSE) file for details.
