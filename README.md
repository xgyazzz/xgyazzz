# 佐藤 優人 / Hiroto Sato (`xgyazzz`)

予防医学を専攻している医学生（第3学年）です。大学の研究室で疫学データの解析や欠損値補完・疾患リスク予測に取り組みつつ、Python と Google Apps Script（GAS）を軸に、データ処理・業務自動化や生成AIを活用したWebツールの試作を行っています。

医療・教育・事務作業などの身近な課題を、小さく動く形にして検証することを大切にしています。

## 取り組んでいること
- **予防医学・疫学**：疾患リスク予測モデルの比較、MAR欠損値補完（MICE / KNN）の検証
- **Pythonによるデータ処理・評価**：統計ベンチマーク、ルーブリック評価パイプライン、定型作業の自動化スクリプト
- **GAS × スプレッドシート業務自動化**：Googleスプレッドシートを軸にした進捗・稼働集計やSlack通知連携の自動化
- **生成AIを活用したWebツール試作**：ブラウザ完結のローカルPDF整理ツールなどのプロトタイピング

## 使用技術
- **メイン**：Python（pandas, scikit-learn, NumPy, matplotlib など）, Google Apps Script（GAS / Googleスプレッドシート・Slack連携）
- **ツール・試作**：Git / GitHub, LLM API, TypeScript / React（生成AIを活用したフロントエンド試作）

## 主なリポジトリ
- **[epidemiology-ml-benchmark](https://github.com/xgyazzz/epidemiology-ml-benchmark)** — 合成コホートデータを用いて、MAR欠損値補完（Median / KNN / MICE）と5年T2DM発症リスク予測モデルを比較検証するベンチマーク
- **[agentops-rubric-evaluator](https://github.com/xgyazzz/agentops-rubric-evaluator)** — 推論前の個人情報（PII）マスキングと差し替え可能なLLMプロバイダを備えたルーブリック評価パイプライン
- **[team-worklog](https://github.com/xgyazzz/team-worklog)** ([デモを開く](https://xgyazzz.github.io/team-worklog/)) — Google Apps Script（GAS）＋ Googleスプレッドシート ＋ Slack連携で動くチーム向け稼働登録・日報集計システム
- **[health-checkup-summary](https://github.com/xgyazzz/health-checkup-summary)** — 架空の健診データCSVからリスク区分を判定し、年代別に集計・グラフ化するシンプルなPythonスクリプト
- **[localpdf-workbench](https://github.com/xgyazzz/localpdf-workbench)** ([デモを開く](https://xgyazzz.github.io/localpdf-workbench/)) — 外部サーバーへファイルを送信せず、ブラウザ内だけでPDFの結合・並び替え・メモ書きができるローカル完結Webツール
