
# VARS model

# Installation (Python 3.12)

Create and activate a local virtual environment inside this folder:

```
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
# Install PyTorch with the right CUDA/CPU build: https://pytorch.org/get-started/locally/
pip install torch==2.3.1 torchvision==0.18.1
pip install -r requirements.txt
# The training scripts import Weights & Biases; set `WANDB_MODE=dryrun` if you prefer offline logging.
```

Start training with:

```
python main.py --path "path/to/dataset"
```
