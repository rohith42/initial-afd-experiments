# Experimenting with vLLM

## Setup

```bash
uv venv --seed
source .venv/bin/activate
uv pip install -r requirements.txt
# Note, had to install CUDA 13.0-compatible version of vLLM explicitly
# https://docs.vllm.ai/en/latest/getting_started/installation/gpu/#pre-built-wheels

# If needed:
uv run huggingface-cli download deepseek-ai/DeepSeek-R1-Distill-Qwen-7B
```

## Run

```bash
vllm serve deepseek-ai/DeepSeek-R1-Distill-Qwen-7B
```