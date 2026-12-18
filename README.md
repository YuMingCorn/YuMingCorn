<p align="center">
  <b>繁體中文</b> | <a href="https://github.com/YuMingCorn/YuMingCorn/blob/main/README.en.md">English</a>
</p>

<h1 align="center">Alan</h1>

<p align="center">
  我是台灣的軟體工程師，開發邊緣裝置影像處理函式庫、小型深度學習模型與 AI Agent 系統。
</p>

<p align="center">
  <a href="https://hackmd.io/@YuMingCorn">HackMD 筆記</a> ·
  <a href="#技術領域">技術領域</a> ·
  <a href="#公開專案">公開專案</a> ·
  <a href="#聯絡方式">聯絡方式</a>
</p>

## 技術領域

| 領域 | 實作範圍 | 工具與介面 |
| :--- | :--- | :--- |
| 邊緣影像處理 | 我用 C11 撰寫無外部依賴的影像處理函式庫。所有函式採用整數定點運算，讓各硬體平台的輸出逐位元組一致。 | C11、CMake、樹莓派、Cortex-M、ESP32、AVR |
| 小型深度學習模型 | 我用 PyTorch 訓練並壓縮小型神經網路，再用 ONNX、TensorRT 與 NCNN 將模型部署至邊緣裝置。 | PyTorch、torch.fx、ONNX、TensorRT、NCNN |
| AI Agent 系統 | 我實作工具呼叫迴圈、參數驗證、工作區路徑限制、權限檢查、token 預算上下文管理與按需載入的 skill 機制。 | Python、uv、OpenAI 相容 API |
| 個人網頁工具 | 我開發本機優先的小型網頁應用程式供日常記錄使用。 | TypeScript、Progressive Web App |

## AI Agent 工作流程

| 工具 | 用途 |
| :--- | :--- |
| <img src="assets/antigravity.png" height="20" align="center" alt="Google Antigravity logo"> Google Antigravity CLI | Google Antigravity CLI 是我日常開發的主要工具。我用它執行實作、程式碼審查、驗證與自訂 skill。我也用它連線至 Google Colab GPU 執行模型訓練實驗。 |
| <img src="assets/claude.svg" height="20" align="center" alt="Claude Code logo"> Claude Code | 我用 Claude Code 維護 subagent 與 skill，並依任務規模將工作分派給 Haiku、Sonnet 或 Opus。Claude Code 也執行 [llm-wiki](https://github.com/YuMingCorn/llm-wiki) 的文件整理與原文核對。 |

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

| 專案 | 實作內容 | 技術棧 | 最後更新 |
| :--- | :--- | :--- | :---: |
| [torchnetaug](https://github.com/YuMingCorn/torchnetaug) | 我以純 PyTorch 實作 ICLR 2022 論文的 Network Augmentation。訓練時將基礎模型放進共用權重的較寬網路。推論時只匯出原模型，不增加計算量。本專案在完成 CIFAR-10 與 CIFAR-100 基準實驗後已於 2026-12-13 封存。 | PyTorch、torch.fx | 2026-12-13 |
| [OpenCV_For_Edge_Device](https://github.com/YuMingCorn/OpenCV_For_Edge_Device) | improc 是不依賴 OpenCV 的 C11 影像處理函式庫，提供色彩轉換、二值化、濾波、形態學、直方圖與幾何轉換。所有函式都採用整數定點運算，可編譯至 x64、arm64、樹莓派、Cortex-M、ESP32 與 AVR。 | C11、CMake | 2026-11-29 |
| [corn_agent](https://github.com/YuMingCorn/corn_agent) | 這份六堂課的教學示範如何以 Python 實作 AI Agent。課程依序實作模型連線驗證、工具呼叫迴圈、參數驗證與工作區路徑限制、權限檢查、token 預算上下文管理與按需載入的 skill。 | Python、uv、OpenAI 相容 API | 2026-11-29 |
| [llm-wiki](https://github.com/YuMingCorn/llm-wiki) | 這是讓大型語言模型維護個人 Markdown 知識庫的空白模板。Claude Code 將論文與文章整理為附頁碼出處的互連頁面。獨立的 agent 逐條比對原文。Hook 與 `tools/lint.py` 檢查密鑰洩漏、格式錯誤與壞連結。 | Python、uv、Node.js、Claude Code | 2026-11-26 |

## 技術筆記

我將技術筆記整理在 HackMD 的 [hackmd.io/@YuMingCorn](https://hackmd.io/@YuMingCorn)。

## 聯絡方式

| 管道 | 位址 |
| :--- | :--- |
| GitHub | [github.com/YuMingCorn](https://github.com/YuMingCorn) |
| Email | [yumingchang9527@gmail.com](mailto:yumingchang9527@gmail.com) |
