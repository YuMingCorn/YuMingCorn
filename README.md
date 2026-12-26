<p align="center">
  <b>繁體中文</b> | <a href="https://github.com/YuMingCorn/YuMingCorn/blob/main/README.en.md">English</a>
</p>

<h1 align="center">Alan</h1>

<p align="center">
  我是台灣的軟體工程師，開發 AI Agent 系統、小型深度學習模型與邊緣裝置影像處理函式庫。
</p>

<p align="center">
  <a href="https://hackmd.io/@YuMingCorn">HackMD 筆記</a> ·
  <a href="#近期工作">近期工作</a> ·
  <a href="#技術領域">技術領域</a> ·
  <a href="#公開專案">公開專案</a> ·
  <a href="#聯絡方式">聯絡方式</a>
</p>

## 近期工作

我在 2026 年 12 月主要開發與維護這三個公開專案，依最近更新排序：

- 開發本機終端機代理 [penna](https://github.com/YuMingCorn/penna)（`v0.11.0`）。它支援全螢幕終端介面、本機瀏覽器介面（`penna web`）、`-p` 管線單次執行、`penna acp` 編輯器協定與 Python SDK `query()`。近期加入 `--ssh` 遠端工作區、單行獨立執行檔安裝、`benchmarks/` 評測套件與 `penna trace` 執行軌跡重播。
- 維護跨 CLI 的 subagent 與 skill 封裝包 [CornStack](https://github.com/YuMingCorn/CornStack)（`v0.3.1`）。專案包含 7 個 subagent 與 21 個 skill，由 `build.ps1` 編譯為 Antigravity CLI、Claude Code 與 Codex 的安裝包，並由 `check.ps1` 驗證輸出。近期新增 `/doc-write`、`/triage`、`/drill-with-docs` 與 `/harness-audit` 工作流程。
- 重構 [llm-wiki](https://github.com/YuMingCorn/llm-wiki) 為以閱讀理解為主的本機知識庫空白模板。新版以 `.agents/skills/` 提供來源匯入、對話複習與 SM-2 間隔複習，並以 BM25 搭配圖譜走訪檢索筆記。

## 技術領域

| 領域 | 實作範圍 | 工具與介面 |
| :--- | :--- | :--- |
| AI Agent 系統 | 我以 Python 開發可連線本機與雲端模型的終端機與本機網頁代理。實作包含權限控制、遠端 SSH 工作區、執行軌跡重播與跨 CLI 的 skill 工作流程。 | Python、uv、Starlette、React、OpenAI 相容 API、Anthropic、Gemini、ACP |
| 小型深度學習模型 | 我以 PyTorch 訓練小型視覺模型，再用 ONNX、TensorRT 與 NCNN 轉換並部署至邊緣裝置。 | PyTorch、torch.fx、ONNX、TensorRT、NCNN |
| 邊緣影像處理 | 我以 C11 撰寫無外部依賴的影像處理演算法。所有運算採用整數定點實作，讓不同硬體架構的輸出逐位元組一致。 | C11、CMake、樹莓派、Cortex-M、ESP32、AVR |

## GitHub 統計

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

## 公開專案

下表依 GitHub 最近推送時間由新到舊排序：

| 專案 | 實作內容 | 技術棧 | 最後更新 |
| :--- | :--- | :--- | :---: |
| [penna](https://github.com/YuMingCorn/penna) | `penna`（`v0.11.0`）是用於程式碼與資料分析的本機終端機代理。支援全螢幕終端介面、本機瀏覽器介面（`penna web`）、`-p` 管線單次執行、`penna acp`、`--ssh` 遠端工作區、Python SDK 與執行軌跡重播。可連線本機 OpenAI 相容伺服器，以及 Anthropic、Gemini 與 OpenAI Codex 原生 API。 | Python、uv、Rich、prompt_toolkit、Starlette、React | 2026-12-26 |
| [CornStack](https://github.com/YuMingCorn/CornStack) | `CornStack`（`v0.3.1`）封裝 7 個 subagent 與 21 個 skill，供 Antigravity CLI、Claude Code 與 Codex 使用。內容分為 Mode、Playbooks、Skills 與 Principles 四層，涵蓋測試驗證、架構審查、文件編修、問題分診、圖表產生、領域詞彙、概念深鑽與效能最佳化。 | Markdown、Python、PowerShell | 2026-12-23 |
| [llm-wiki](https://github.com/YuMingCorn/llm-wiki) | `llm-wiki` 是以閱讀理解為主的本機知識庫空白模板。`.agents/skills/` 產出閱讀導讀與附出處的 Markdown 頁面，並提供對話複習與 SM-2 間隔複習。檢索採用 BM25 與圖譜走訪，結構、連結與文字品質由 `tools/lint.py` 檢查。 | Python、uv、Markdown | 2026-12-20 |
| [torchnetaug](https://github.com/YuMingCorn/torchnetaug) | 我以純 PyTorch 實作 ICLR 2022 論文的 Network Augmentation。訓練時將基礎模型放進共用權重的較寬網路。推論時只匯出原模型，不增加計算量。本專案在完成 CIFAR-10 與 CIFAR-100 基準實驗後，於 2026-12-13 收尾封存。 | PyTorch、torch.fx | 2026-12-13 |
| [OpenCV_For_Edge_Device](https://github.com/YuMingCorn/OpenCV_For_Edge_Device) | `improc` 是不依賴 OpenCV 的 C11 影像處理函式庫，提供色彩轉換、二值化、濾波、形態學、直方圖與幾何轉換。所有函式都採用整數定點運算，可編譯至 x64、arm64、樹莓派、Cortex-M、ESP32 與 AVR。 | C11、CMake | 2026-11-29 |
| [corn_agent](https://github.com/YuMingCorn/corn_agent) | 這份六堂課的教學示範如何以 Python 實作 AI Agent。課程依序實作模型連線驗證、工具呼叫迴圈、參數驗證與工作區路徑限制、權限檢查、token 預算上下文管理與按需載入的 skill。 | Python、uv、OpenAI 相容 API | 2026-11-29 |

## 技術筆記

我將技術筆記整理在 HackMD 的 [hackmd.io/@YuMingCorn](https://hackmd.io/@YuMingCorn)。

## 聯絡方式

| 管道 | 位址 |
| :--- | :--- |
| GitHub | [github.com/YuMingCorn](https://github.com/YuMingCorn) |
| Email | [yumingchang9527@gmail.com](mailto:yumingchang9527@gmail.com) |
