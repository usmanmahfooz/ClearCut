<div align="center">

<img src="docs/banner-3d.gif" alt="Animated 3D ClearCut banner with an illustrative ceramic product cutout reveal and the genuine ClearCut logo" width="100%">

# ClearCut: Self-Hosted AI Background Remover and Image Resizer

**Self-hosted, open-source background removal. Upload an image, get a transparent PNG at full resolution, resize it, download it. Runs on CPU.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](requirements.txt)
[![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white)](backend/main.py)
[![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-CPU-005CED?style=flat-square&logo=onnx&logoColor=white)](backend/remover.py)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)
[![License: MIT](https://img.shields.io/badge/code-MIT-F5C542?style=flat-square)](LICENSE)

[Before & after](#before--after-demo) · [Features](#features) · [Quick start](#quick-start-with-docker) · [Run without Docker](#run-without-docker) · [API](#api-endpoints) · [Model licensing](#model-licensing) · [Deployment](#deployment-notes)

</div>

---

## Before & after demo

<img src="docs/clearcut-before-after.jpg" alt="ClearCut AI background removal example: a ceramic mug with an original background and a transparent PNG generated locally by ONNX Runtime on CPU" width="100%">

This is an actual output from ClearCut's CPU inference endpoint, using a synthetic product photograph made for this demo. The original and transparent PNG are both 800 × 640; a resize to 400 × 320 was also verified. Model weights are not included, and the [separate model license](MODEL-LICENSING.md) still applies.

## Overview

ClearCut is a self-hostable AI background remover and image resizer. It combines a FastAPI backend, ONNX Runtime
CPU inference with the RMBG-1.4 segmentation model, and a responsive browser interface for transparent PNG export and
custom image dimensions. No cloud API, no upload to third parties, no GPU required.

## Features

| | |
|---|---|
| **Background removal** | Remove image backgrounds and export transparent PNG files |
| **Full resolution** | The output keeps the source image dimensions |
| **Image resizer** | Set a custom width and height; resampling uses Pillow's Lanczos filter |
| **Before and after** | Switch between the original and processed preview before downloading |
| **Runs anywhere** | Run locally with Python or deploy with Docker Compose |
| **CPU inference** | ONNX Runtime on the CPU; no dedicated GPU is required |

## Technology

| Layer | Stack |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Inference | ONNX Runtime, RMBG-1.4 (quantized ONNX) |
| Image processing | Pillow, NumPy |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Docker, Docker Compose |

## Quick start with Docker

Docker downloads the quantized RMBG-1.4 model during the image build. Review the [model license](#model-licensing) before use.

```bash
git clone https://github.com/usmanmahfooz/ClearCut.git
cd ClearCut
```

For use on your own computer only, edit `docker-compose.yml` before starting: replace the `8000:8000` port mapping with `127.0.0.1:8000:8000`. Keep the container's `HOST: 0.0.0.0` unchanged. The original mapping publishes the port on network interfaces, not just localhost. Docker Engine releases before 28.0.0 have a [known loopback publishing limitation](https://docs.docker.com/engine/network/port-publishing/), so use a current release and a trusted network.

```bash
docker compose up -d --build
```

Open http://127.0.0.1:8000. Stop the application with:

```bash
docker compose down
```

## Run without Docker

Use Python 3.11 or newer and make sure you have permission to download and use the RMBG-1.4 model.

<details open>
<summary><b>Windows PowerShell</b></summary>

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
New-Item -ItemType Directory -Force models | Out-Null
python -c "import urllib.request; urllib.request.urlretrieve('https://huggingface.co/JCTN/RMBG-1.4/resolve/main/onnx/model_quantized.onnx?download=true', 'models/model_quantized.onnx')"
$env:HOST = "127.0.0.1"
python run.py
```

</details>

<details open>
<summary><b>Linux or macOS</b></summary>

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
mkdir -p models
python -c "import urllib.request; urllib.request.urlretrieve('https://huggingface.co/JCTN/RMBG-1.4/resolve/main/onnx/model_quantized.onnx?download=true', 'models/model_quantized.onnx')"
HOST=127.0.0.1 python run.py
```

</details>

Open http://127.0.0.1:8000. The example commands bind the local launcher to loopback. For intentional network hosting, see [deployment notes](#deployment-notes).

### Configuration

| Variable | Default | Purpose |
|---|---|---|
| `HOST` | `0.0.0.0` | Address the server binds to; set `127.0.0.1` for local use |
| `PORT` | `8000` | Port the server listens on |

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Open the studio |
| GET | `/health` | Check engine status |
| POST | `/remove-background` | Upload an image and return a transparent PNG |
| POST | `/resize-image` | Resize a processed image |

## Project structure

```text
ClearCut/
├── backend/
│   ├── main.py            # FastAPI app and routes
│   └── remover.py         # RMBG-1.4 inference with ONNX Runtime
├── frontend/
│   ├── index.html         # Studio interface
│   ├── style.css
│   └── app.js
├── models/                # Model weights are downloaded here (not committed)
├── outputs/               # Processed images
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── run.py                 # Local launcher
```

## Model licensing

ClearCut's original application code is MIT licensed. **The RMBG-1.4 model is not covered by the MIT license.** It is
developed by BRIA AI and distributed under the separate `bria-rmbg-1.4` terms, which restrict use to non-commercial
purposes unless a separate commercial agreement applies. Read the current terms before downloading, building or
deploying the model:

- Model card: https://huggingface.co/briaai/RMBG-1.4
- Quantized ONNX mirror used by this project: https://huggingface.co/JCTN/RMBG-1.4/tree/main/onnx
- BRIA model license information: https://bria.ai/bria-huggingface-model-license-agreement/

The Dockerfile downloads the model at build time instead of committing the model binary to this repository. A Docker
image that includes the model weights remains subject to the model's separate license.

## Sample images

The photographic demo samples from the original development archive are not included in this repository. The
interface covers the core upload, background-removal, preview, download and resize workflow and does not depend on
sample assets.

## Deployment notes

- For intentional network hosting, choose the bind address and firewall rules appropriate to your deployment. Opening localhost in a browser does not itself restrict access from other devices.
- Configure authentication, HTTPS and request-size limits with a reverse proxy such as Nginx when hosting publicly.
- The app has no user authentication. Do not expose it to the public internet without evaluating abuse controls,
  upload limits, output retention and rate limiting.
- Start with one Uvicorn worker on a low-memory VPS, because each worker loads its own copy of the model.
- Processed images are written to `outputs/`; configure cleanup and persistent storage to suit your deployment.

## License

The ClearCut application code is licensed under the [MIT License](LICENSE). Third-party model weights and any sample
assets have separate licensing terms; see [Model licensing](#model-licensing).

<div align="center">
<sub>Built by <a href="https://usmanmahfooz.github.io/#about">Usman Mahfooz (UsmanWithAi)</a>. If ClearCut is useful to you, star the repository.</sub>
</div>
