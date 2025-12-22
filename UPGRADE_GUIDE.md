# Engineering Upgrade Guide

This repository was refreshed for Python 3.12 while keeping the original model structure and numerical behavior intact. The key engineering updates are summarized below.

## Runtime and dependency updates
- **Python:** Standardized on Python 3.12 with per-component virtual environments.
- **PyTorch:** Upgraded to `torch==2.3.1` and `torchvision==0.18.1` (install the CUDA build that matches your platform if needed).
- **Video I/O:** Removed the legacy `pyav` dependency in favor of the built-in `torchvision.io`/FFmpeg readers and the `imageio[ffmpeg]` stack used by MoviePy.
- **Data science stack:** Refreshed to current stable releases (`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `einops`, `tqdm`).
- **GUI stack:** Updated `PyQt5` to the latest 5.15 series release that supports Python 3.12.
- **Experiment tracking:** Pinned `wandb` for evaluation logging (set `WANDB_MODE=dryrun` to avoid network calls when needed).
- **Cleanup:** Dropped unused packages such as `mvtorch` to avoid installation issues on modern Python versions.

## Environment setup
The project is split into two runnable components. Create a dedicated virtual environment in each folder (or reuse one) and install the refreshed requirements:

```bash
# Model training/evaluation
cd "VARS model"
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install torch==2.3.1 torchvision==0.18.1
pip install -r requirements.txt

# Interface
cd "VARS interface"
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install torch==2.3.1 torchvision==0.18.1
pip install -r requirements.txt
```

Install the appropriate CUDA wheel for your hardware following the official PyTorch instructions if you need GPU acceleration.

## Model fidelity
The code changes are limited to environment, packaging, and documentation updates. No model architectures, weights, or data processing logic were modified.
