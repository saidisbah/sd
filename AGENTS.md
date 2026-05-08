# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is AUTOMATIC1111's **Stable Diffusion Web UI** — a Python/Gradio application for AI image generation. Single-process monolith serving both web UI and REST API on port 7860.

### Python Version

Python 3.10 is required (the codebase supports 3.7–3.11; CI uses 3.10.6). The venv at `/workspace/venv` uses Python 3.10.

### Environment Activation

```bash
source /workspace/venv/bin/activate
```

### Key Gotchas

1. **No GPU available** — always use `--skip-torch-cuda-test --use-cpu all --no-half` flags when launching.
2. **Stability-AI repos are down** — the `stablediffusion` repo no longer exists on GitHub. The environment uses `https://github.com/nlile/stablediffusion.git` as a fork (cloned into `repositories/stable-diffusion-stability-ai`). Set `STABLE_DIFFUSION_REPO` and `STABLE_DIFFUSION_COMMIT_HASH` env vars when running `launch.py` with `prepare_environment`.
3. **pip must be <24.1** — `torchsde==0.2.5` has invalid metadata that newer pip rejects. The venv pins pip 24.0.
4. **setuptools must be 69.x** — newer setuptools removed `pkg_resources` which CLIP's `setup.py` needs. The venv uses setuptools 69.5.1.
5. **CPU-only torch** — installed from `https://download.pytorch.org/whl/cpu` index.

### Lint

- **Python:** `source venv/bin/activate && ruff .` (ruff 0.0.272, config in `pyproject.toml`)
- **JavaScript:** `npm run lint` (ESLint 8.x)

### Tests

Tests are API integration tests requiring a running server:

```bash
source venv/bin/activate

# Start test server in background:
python launch.py --skip-prepare-environment --skip-torch-cuda-test --test-server \
  --do-not-download-clip --no-half --disable-opt-split-attention --use-cpu all \
  --api-server-stop &

# Wait for server, then run tests:
wait-for-it --service 127.0.0.1:7860 -t 300
python -m pytest -vv --verify-base-url test

# Stop server after tests:
curl -XPOST http://127.0.0.1:7860/sdapi/v1/server-stop
```

### Running the Dev Web UI

```bash
source venv/bin/activate
python launch.py --skip-prepare-environment --skip-torch-cuda-test --no-half \
  --disable-opt-split-attention --disable-nan-check --use-cpu all --api \
  --ckpt test/test_files/empty.pt --listen
```

The UI will be at `http://localhost:7860`. Use `--disable-nan-check` since the empty test model produces NaN outputs. Generated images will be noise (expected without a real model).

### Dependency Installation (full rebuild)

If you need to re-run dependency installation from scratch:

```bash
source venv/bin/activate
STABLE_DIFFUSION_REPO=https://github.com/nlile/stablediffusion.git \
STABLE_DIFFUSION_COMMIT_HASH=47b6b607fdd31875c9279cd2f4f16b92e4ea958e \
TORCH_INDEX_URL=https://download.pytorch.org/whl/cpu \
python launch.py --skip-torch-cuda-test --exit
```
