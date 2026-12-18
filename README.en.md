<p align="center">
  <a href="https://github.com/YuMingCorn">繁體中文</a> | <b>English</b>
</p>

<h1 align="center">Alan</h1>

<p align="center">
  I am a software engineer in Taiwan. I build edge image-processing libraries, small deep learning models, and AI agent systems.
</p>

<p align="center">
  <a href="https://hackmd.io/@YuMingCorn">HackMD notes</a> ·
  <a href="#focus-areas">Focus areas</a> ·
  <a href="#public-repositories">Public repositories</a> ·
  <a href="#contact">Contact</a>
</p>

## Focus areas

| Area | Scope | Stack |
| :--- | :--- | :--- |
| Edge image processing | I write standalone image-processing routines in C11. Every routine uses integer fixed-point arithmetic so every target platform produces byte-for-byte identical output. | C11, CMake, Raspberry Pi, Cortex-M, ESP32, AVR |
| Small deep learning models | I train and compress small neural networks in PyTorch. I convert and deploy those models to edge devices with ONNX, TensorRT, and NCNN. | PyTorch, torch.fx, ONNX, TensorRT, NCNN |
| AI agent systems | I build tool-calling loops, argument validation, workspace path restrictions, permission checks, token-budget context management, and on-demand skills. | Python, uv, OpenAI-compatible APIs |
| Personal web tools | I build local-first small web applications for daily tracking. | TypeScript, Progressive Web App |

## AI agent workflow

| Tool | Usage |
| :--- | :--- |
| <img src="assets/antigravity.png" height="20" align="center" alt="Google Antigravity logo"> Google Antigravity CLI | I use Google Antigravity CLI as my primary tool for daily development. I run implementation, code review, verification, and custom skills with it. I also connect to Google Colab GPUs through it for training runs. |
| <img src="assets/claude.svg" height="20" align="center" alt="Claude Code logo"> Claude Code | I use Claude Code with custom subagents and skills that route tasks to Haiku, Sonnet, or Opus by task scope. Claude Code also runs page generation and source verification in [llm-wiki](https://github.com/YuMingCorn/llm-wiki). |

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

| Repository | Description | Stack | Last updated |
| :--- | :--- | :--- | :---: |
| [torchnetaug](https://github.com/YuMingCorn/torchnetaug) | I implemented Network Augmentation from ICLR 2022 in pure PyTorch. Training runs the base model inside weight-shared wider subnetworks. Export keeps only the base model, so inference cost stays unchanged. I archived the repository on 2026-12-13 after completing CIFAR-10 and CIFAR-100 benchmarks. | PyTorch, torch.fx | 2026-12-13 |
| [OpenCV_For_Edge_Device](https://github.com/YuMingCorn/OpenCV_For_Edge_Device) | improc is a C11 image-processing library with no OpenCV dependency. It implements color conversion, thresholding, filtering, morphology, histograms, and geometric transforms with integer fixed-point arithmetic. It compiles for x64, arm64, Raspberry Pi, Cortex-M, ESP32, and AVR. | C11, CMake | 2026-11-29 |
| [corn_agent](https://github.com/YuMingCorn/corn_agent) | This six-lesson tutorial builds an AI agent in Python. Each lesson adds one capability: model connection checks, tool-calling loops, argument validation with workspace path restrictions, permission checks, token-budget context management, and on-demand skills. | Python, uv, OpenAI-compatible APIs | 2026-11-29 |
| [llm-wiki](https://github.com/YuMingCorn/llm-wiki) | This repository is a blank template for a personal Markdown knowledge base that a large language model maintains. Claude Code organizes papers and articles into cross-linked pages with page-number citations. A separate agent verifies each claim against the source text. Hooks and `tools/lint.py` check for leaked secrets, format errors, and broken links. | Python, uv, Node.js, Claude Code | 2026-11-26 |

## Technical notes

I publish technical notes on HackMD at [hackmd.io/@YuMingCorn](https://hackmd.io/@YuMingCorn).

## Contact

| Channel | Link |
| :--- | :--- |
| GitHub | [github.com/YuMingCorn](https://github.com/YuMingCorn) |
| Email | [yumingchang9527@gmail.com](mailto:yumingchang9527@gmail.com) |
