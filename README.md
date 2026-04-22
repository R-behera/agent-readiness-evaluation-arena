# Agent Readiness Evaluation Arena

AI teams need dynamic environments to understand whether agents can handle real operating conditions before deployment.

Inspired by [facebookresearch/meta-agents-research-environments](https://github.com/facebookresearch/meta-agents-research-environments).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/agent-readiness-evaluation-arena/`
