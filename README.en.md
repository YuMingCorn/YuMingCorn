<p align="center">
  <a href="https://github.com/YuMingCorn">繁體中文</a> | <b>English</b>
</p>

<h1 align="center">Alan</h1>

<p align="center">
  I am a software engineer in Taiwan. I build AI agent systems, small deep learning models, and edge image-processing libraries.
</p>

<p align="center">
  <a href="https://hackmd.io/@YuMingCorn">HackMD notes</a> ·
  <a href="#recent-work">Recent work</a> ·
  <a href="#focus-areas">Focus areas</a> ·
  <a href="#public-repositories">Public repositories</a> ·
  <a href="#contact">Contact</a>
</p>

## Recent work

In December 2026, I focused on three public repositories, ordered by latest push:

- I build [penna](https://github.com/YuMingCorn/penna) (`v0.11.0`), a local terminal agent for coding and data analysis. It runs in a fullscreen terminal UI, a local browser UI (`penna web`), `-p` Unix pipes, `penna acp`, and the Python SDK `query()`. Recent releases add `--ssh` remote workspaces, standalone installers, a `benchmarks/` suite, and `penna trace` execution replay.
- I maintain [CornStack](https://github.com/YuMingCorn/CornStack) (`v0.3.1`), a package of 7 subagents and 21 skills. The `build.ps1` script compiles sources into bundles for Antigravity CLI, Claude Code, and Codex, and `check.ps1` validates the output. Recent updates add `/doc-write`, `/triage`, `/drill-with-docs`, and `/harness-audit`.
- I refactored [llm-wiki](https://github.com/YuMingCorn/llm-wiki) into a blank template for a local knowledge base focused on reading. Workflows in `.agents/skills/` handle source ingestion, conversational study, and SM-2 spaced repetition. Search combines BM25 with graph traversal.

## Focus areas

| Area | Scope | Stack |
| :--- | :--- | :--- |
| AI agent systems | I build local terminal and browser agents in Python for local and cloud models. Work covers permission control, remote SSH workspaces, execution trace replay, and cross-CLI skill workflows. | Python, uv, Starlette, React, OpenAI-compatible APIs, Anthropic, Gemini, ACP |
| Small deep learning models | I train small vision models in PyTorch, then convert and deploy them to edge devices with ONNX, TensorRT, and NCNN. | PyTorch, torch.fx, ONNX, TensorRT, NCNN |
| Edge image processing | I write standalone C11 image-processing routines with integer fixed-point arithmetic. Every target architecture produces byte-for-byte identical output. | C11, CMake, Raspberry Pi, Cortex-M, ESP32, AVR |

## GitHub statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=YuMingCorn&show_icons=true&theme=transparent&hide_border=true" alt="YuMingCorn GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YuMingCorn&layout=compact&theme=transparent&hide_border=true" alt="YuMingCorn top languages" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=YuMingCorn&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=YuMingCorn&theme=default" />
    <img alt="YuMingCorn GitHub contributions" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=YuMingCorn&theme=default" />
  </picture>
</p>

## Public repositories

This table sorts public repositories by latest GitHub push date:

| Repository | Description | Stack | Last updated |
| :--- | :--- | :--- | :---: |
| [penna](https://github.com/YuMingCorn/penna) | `penna` (`v0.11.0`) is a local terminal agent for coding and data analysis. It supports a fullscreen terminal UI, a local browser UI (`penna web`), `-p` single-shot pipes, `penna acp`, `--ssh` remote workspaces, a Python SDK, and execution trace replay. Supported backends include local OpenAI-compatible servers and native Anthropic, Gemini, and OpenAI Codex APIs. | Python, uv, Rich, prompt_toolkit, Starlette, React | 2026-12-26 |
| [CornStack](https://github.com/YuMingCorn/CornStack) | `CornStack` (`v0.3.1`) packages 7 subagents and 21 skills for Antigravity CLI, Claude Code, and Codex. Skills sit in four layers: Mode, Playbooks, Skills, and Principles. They cover verification, architecture audits, technical writing, triage, diagram generation, domain lexicons, concept drilling, and optimization. | Markdown, Python, PowerShell | 2026-12-23 |
| [llm-wiki](https://github.com/YuMingCorn/llm-wiki) | `llm-wiki` is a blank template for a local knowledge base focused on reading. Workflows in `.agents/skills/` generate reading guides, cited Markdown pages, conversational study, and SM-2 spaced repetition sessions. Search combines BM25 with graph traversal, and `tools/lint.py` checks structure, links, and prose quality. | Python, uv, Markdown | 2026-12-20 |
| [torchnetaug](https://github.com/YuMingCorn/torchnetaug) | I implemented Network Augmentation from ICLR 2022 in pure PyTorch. Training runs the base model inside weight-shared wider subnetworks. Export keeps only the base model, so inference cost stays unchanged. Research concluded on 2026-12-13 after the CIFAR-10 and CIFAR-100 benchmarks. | PyTorch, torch.fx | 2026-12-13 |
| [OpenCV_For_Edge_Device](https://github.com/YuMingCorn/OpenCV_For_Edge_Device) | `improc` is a C11 image-processing library with no OpenCV dependency. It implements color conversion, thresholding, filtering, morphology, histograms, and geometric transforms with integer fixed-point arithmetic. Target platforms include x64, arm64, Raspberry Pi, Cortex-M, ESP32, and AVR. | C11, CMake | 2026-11-29 |
| [corn_agent](https://github.com/YuMingCorn/corn_agent) | This six-lesson tutorial builds an AI agent in Python. Each lesson adds one capability: model connection checks, tool-calling loops, argument validation with workspace path restrictions, permission checks, token-budget context management, and on-demand skills. | Python, uv, OpenAI-compatible APIs | 2026-11-29 |

## Technical notes

I publish technical notes on HackMD at [hackmd.io/@YuMingCorn](https://hackmd.io/@YuMingCorn).

## Contact

| Channel | Link |
| :--- | :--- |
| GitHub | [github.com/YuMingCorn](https://github.com/YuMingCorn) |
| Email | [yumingchang9527@gmail.com](mailto:yumingchang9527@gmail.com) |
