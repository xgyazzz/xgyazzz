# 佐藤 優人 / Hiroto Sato (`xgyazzz`)

[日本語](#日本語) | [English](#english)

---

## 日本語

**予防医学**を専門とする医学生です。**疫学における統計的機械学習**、**AIエージェント運用（AgentOps）**、**プライバシー重視のローカル完結Webツール**の設計・開発に取り組んでいます。
大学の研究室では疾患リスク予測に向けた疫学モデリングや欠損値補完を研究しつつ、再現性の高いML/LLMパイプラインや実用的なローカルファースト・ソフトウェアを制作しています。

### 注力分野
- **予防医学・疫学の統計的機械学習**: 大学研究室での疾患リスク予測、欠損値補完（MICE / KNN）、生存時間・コホート解析、再現可能な疫学ベンチマークの構築
- **AgentOps・自動化**: 再現可能なLLM評価パイプライン設計、構造化出力のバリデーション、個人情報（PII）に配慮したデータ前処理
- **フルスタック開発・DevOps**: Python、TypeScript / React、Git/GitHubワークフロー（Issue / PR / Actions CI）、Docker、クライアントサイド完結のプライバシー保護Webアプリ

### 技術スタック
- **言語**: Python, TypeScript / JavaScript, SQL, Bash / PowerShell
- **機械学習・疫学**: scikit-learn, pandas, NumPy, 統計モデリング, 再現可能な評価パイプライン
- **Web・インフラ**: React, Vite, Tailwind CSS, Git, GitHub Actions, Docker, Linux
- **AI・エージェント**: LLM API, プロンプトエンジニアリング, 構造化ルーブリック評価

### 主なプロジェクト
- **[epidemiology-ml-benchmark](https://github.com/xgyazzz/epidemiology-ml-benchmark)** — MAR欠損値補完（中央値 / KNN / MICE）と5年以内の2型糖尿病（T2DM）発症リスク予測モデル（ロジスティック回帰 / ランダムフォレスト / HistGradientBoosting）を比較する、Docker・GitHub Actions CI対応の再現可能ベンチマーク。
- **[agentops-rubric-evaluator](https://github.com/xgyazzz/agentops-rubric-evaluator)** — 推論前PIIマスキング、差し替え可能なLLMプロバイダ、Docker、GitHub Actions CIを備えた、ルーブリックベースの文書評価向けモジュラーAgentOpsパイプライン。
- **[localpdf-workbench](https://github.com/xgyazzz/localpdf-workbench)** ([デモを開く](https://xgyazzz.github.io/localpdf-workbench/)) — 機密ファイルを外部サーバーへ一切送信せず、ブラウザ内だけでPDFの結合・複数選択による再構成・並び替え・日本語付箋メモ・一括リネーム保存まで完結できる100%ローカル動作のPDFワークベンチ。

---

## English

Medical student conducting research in **preventive medicine**, focusing on **statistical machine learning in epidemiology**, **AI Agents (AgentOps)**, and **privacy-first web tools**.
In my university lab, I work on epidemiological modeling and missing-data imputation for disease risk prediction, while also building reproducible ML/LLM pipelines and practical local-first software.

### Focus Areas
- **Preventive Medicine & Statistical ML in Epidemiology**: Disease risk prediction, missing-data imputation (MICE / KNN), survival & cohort analysis, and reproducible epidemiological benchmarks in a university research lab
- **AgentOps & Automation**: Designing reproducible LLM evaluation pipelines, structured output validation, and PII-safe data preprocessing
- **Full-Stack & DevOps**: Python, TypeScript / React, Git/GitHub workflow (Issue / PR / Actions CI), Docker, and client-side privacy-preserving web apps

### Tech Stack
- **Languages**: Python, TypeScript / JavaScript, SQL, Bash / PowerShell
- **ML / Epidemiology**: scikit-learn, pandas, NumPy, Statistical Modeling, Reproducible Evaluation Pipelines
- **Web & Infrastructure**: React, Vite, Tailwind CSS, Git, GitHub Actions, Docker, Linux
- **AI / Agents**: LLM APIs, Prompt Engineering, Structured Rubric Evaluation

### Featured Projects
- **[epidemiology-ml-benchmark](https://github.com/xgyazzz/epidemiology-ml-benchmark)** — Reproducible epidemiology & ML benchmark comparing MAR missing-data imputation (Median / KNN / MICE) and 5-year T2DM risk prediction models (Logistic Regression / Random Forest / HistGradientBoosting) with Docker and GitHub Actions CI.
- **[agentops-rubric-evaluator](https://github.com/xgyazzz/agentops-rubric-evaluator)** — A modular AgentOps pipeline for rubric-based document evaluation with PII redaction, pluggable LLM providers, Docker support, and GitHub Actions CI.
- **[localpdf-workbench](https://github.com/xgyazzz/localpdf-workbench)** ([Live Demo](https://xgyazzz.github.io/localpdf-workbench/)) — A 100% browser-local PDF workbench for merging, multi-select combining, reordering, annotating, and batch-renaming PDFs without uploading sensitive documents to external servers.
