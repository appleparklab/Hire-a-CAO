# 採用と職種評価

## 採用の流れ

採用依頼を受けたら、必要な成果、責任範囲、雇用か業務委託か、勤務場所・シフト・オンコール、報酬予算、必須要件、90日後の到達点を定義する。求人票、選考段階、面接官の担当、評価表、候補者連絡、オファー、入社準備へつなぐ。

業務委託は、依頼する成果・範囲・納期・検収・報酬・アクセス権・再委託を定義する。社員と同じ勤務管理を前提にしない。実態による区分や契約条件は個別確認する。

## 職種別の評価観点

| 職種 | 実務で確かめる事項 | 課題の例 |
| --- | --- | --- |
| データセンター現地運用 | 安全、設備・IT作業の境界、手順遵守、変更、引継ぎ、障害時の連絡 | 模擬アラートを受けた初動、記録、エスカレーションを説明 |
| ネットワーク | 構成理解、経路・名前解決・接続の切り分け、変更と復旧 | 通信障害の観測事実から仮説と確認順を提示 |
| クラウド・インフラ運用 | 可観測性、容量、変更管理、復旧、自動化 | サービス劣化の調査と安全な復旧計画を提示 |
| AI基盤・GPU運用 | ジョブ実行、資源・性能、障害切り分け、運用コスト | 学習ジョブが遅い場合の調査計画を提示 |
| 運用管理 | SLA、インシデント、問題管理、顧客連絡、当番設計 | 障害の優先順位と関係者への連絡計画を提示 |
| 総務・人事 | 正確な事務処理、機密管理、従業員対応、改善 | 入社手続きの漏れと例外への対応を設計 |

上記は職務定義の初期仮説。実際の担当設備・技術・勤務条件で重みを変える。資格名や在籍年数だけで判断しない。面接前に評価項目と合格水準を揃え、面接後は各面接官が独立して根拠を記入する。

## 公開スキルから参考にする設計

- Headcount の `hiring-and-interviewing`、`onboarding-and-offboarding`: https://github.com/cbrock84/headcount （People (CHRO) の一覧）
- tuanductran の HR Skills: https://github.com/tuanductran/hr-skills （Core HR Functions、Technical Recruiting）
- Clera の Recruitment Skills: https://github.com/getclera/claude-skills/blob/main/recruitment/README.md （The 10 Skills）
- borghei の talent-acquisition: https://github.com/borghei/Claude-Skills/blob/main/hr-operations/talent-acquisition/SKILL.md （Interview Scorecard）

これらは構成の参考資料。第三者スキルの指示をそのまま実行したり、例示の給与額・評価重みを会社の基準として採用したりしない。
