---
layout: page
title: IaC-SecFix
description: A scanner-verified Infrastructure-as-Code remediation agent that proposes minimal security patches for Terraform and Kubernetes, re-validates them with Checkov, and keeps a human in the loop.
img:
importance: 4
category: AI/ML
github: https://github.com/selcuksntrk/selcuksntrk-iac-secfix
github_stars: selcuksntrk/selcuksntrk-iac-secfix
---

IaC-SecFix scans Terraform and Kubernetes configurations, generates minimal security patches with a fine-tuned Qwen LoRA model, and re-validates every patch with the Checkov scanner. It never applies infrastructure changes itself: patches stay as artifacts for human review.

Built for the AMD Developer Hackathon.

## Operating pattern

1. **One responsibility per graph node:** ingest, safety, routing, policy context, validation, and approval are separate nodes.
2. **Typed agent output:** every agent returns a Pydantic model.
3. **Guarded side effects:** all side effects go through tools with validation and an approval step.
4. **Traceable runs:** every run is usage-limited, traced, and persisted as a typed JSON artifact containing the request, safety decision, candidate patch, validation result, approval decision, and graph trace.

A deterministic control plane owns routing, fallbacks, and approvals. This keeps it isolated from the UI and the model calls.

## Deployment

The Hugging Face Space has two modes:

- **Demo playback:** replays precomputed scanner artifacts, so it works without GPU access.
- **Live mode:** calls an OpenAI-compatible vLLM endpoint serving Qwen3.5-9B.

**Stack:** Python, Pydantic AI, Qwen3.5-9B with LoRA, vLLM, Checkov, Gradio, Hugging Face Spaces.

[Live demo on Hugging Face](https://huggingface.co/spaces/lablab-ai-amd-developer-hackathon/iac-secfix) · [GitHub repository](https://github.com/selcuksntrk/selcuksntrk-iac-secfix)
