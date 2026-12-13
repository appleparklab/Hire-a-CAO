# Hire a CAO (Virtual Chief Administrative Officer)

> **Your AI-powered Chief Administrative Officer for startups — from HR, legal, and finance to ISMS security and incident ops.**  
> スタートアップのバックオフィス・管理部門（人事・法務・総務経理・セキュリティ/ISMS・障害対応）を一気通貫で担う **AI バーチャルCAO スキルセット**。

---

## English

### What is Hire-a-CAO?

Early-stage startups and AI/infrastructure teams face complex back-office, compliance, and operational demands long before they can afford a full-time Chief Administrative Officer (CAO) or dedicated legal/HR/security departments.

**Hire-a-CAO** is a modular suite of **Agent Skills** (`SKILL.md`) designed for AI coding & work agents (Antigravity, Codex, Claude Code, Cursor, etc.). Instead of generic advice, it equips your AI agent with structured workflows, Japanese & startup-grade compliance guardrails, and domain-specific playbooks.

### Included Skills (6 Modules)

| Skill | Role | What It Does |
| --- | --- | --- |
| **`virtual-cao`** | Orchestrator | Coordinates all back-office domains end-to-end with compact, legally sound specifications and a 5-bar cross-domain harness verification gate (TP/substance, legal/export, hiring compliance, security/cross-border data, incident/lifecycle). |
| **`hr-skill`** | HR & Recruiting | Full-company hiring & L1–L5 leveling rubrics (Tech/SRE/AI, PdM/EM/TPM, Marketing/Sales/BizDev/CS, Finance/CFO/Accounting PM, Legal/HR, Advisors), hiring/labor/cross-border compliance bars, scorecards, grading, and work rules. |
| **`legal-contract-skill`** | Legal & Compliance | NDA, contractor agreements (Freelance Act), SaaS/AI/DC terms, contract-vs-delivery substance checks, export control (FEFTA deemed export / EAR entry), IP/OSS, and corporate governance / SO. |
| **`finance-procurement-skill`** | Finance, Tax & TP | Transfer Pricing (FAR/DEMPE/ALP/benefit test), cross-border IT/cloud/DC/trade tax (PE, WHT, reverse-charge VAT, customs), approval workflows, invoice/e-bookkeeping, GPU/DC fixed assets, and SO tax checks. |
| **`security-isms-skill`** | Security & ISMS | Customer security questionnaire drafts (zero false-claim bar), lightweight ISMS / SOC 2 gap checks, AI no-training guarantees, and cross-border data transfer (APPI Art. 28) / subprocessor governance. |
| **`incident-ops-skill`** | Incident & Access Ops | Night/holiday incident customer reporting, statutory breach notification gates, postmortems, late-night labor care, and onboarding/offboarding immediate access revocation (PC, GPU, DC badge, VPN). |

### Quick Start

```bash
# Clone into your skills directory or install with your agent's skill loader
git clone https://github.com/appleparklab/Hire-a-CAO.git
```

Copy the folders under `skills/` into your agent's skills directory (e.g., `~/.agents/skills/` or `~/.gemini/config/plugins/<your-plugin>/skills/`), then simply ask your agent in natural language:
- *"Draft an NDA review and check IP/OSS clauses using `legal-contract-skill`."*
- *"Design an onboarding & GPU/VPN access checklist using `incident-ops-skill`."*
- *"Run a lightweight ISMS gap check for our AI infrastructure startup using `security-isms-skill`."*

---

## 日本語

### Hire-a-CAO とは？

立ち上げ期のスタートアップや AI・インフラ・ネットワーク企業では、専任の CAO（最高総務責任者）や法務・人事・セキュリティ部門を置く前から、契約審査、労務・採用、購買決裁、ISMS/セキュリティチェックシート、障害対応など高度な管理業務が求められます。

**Hire-a-CAO** は、AI エージェント（Antigravity / Codex / Claude Code / Cursor 等）にそのまま組み込める **実務特化型 Agent Skills（`SKILL.md`）セット** です。一般的なアドバイスではなく、日本の商習慣・法規制・スタートアップの実務に即した手順とガードレールを AI に実装します。

### 収録スキル（6モジュール）

| スキル名 | 担当領域 | できること |
| --- | --- | --- |
| **`virtual-cao`** | 統括オーケストレーター | バックオフィス全領域を横断し、5大横断ハードバー（移転価格・法務実態・労務・越境データ・障害/権限）を組み込んだハーネス検証ループで一気通貫実行。 |
| **`hr-skill`** | 人事・全職種採用・労務 | 全職種（テック/PM、マーケ/営業/BizDev/CS、財務/CFO/経理/経理財務PM、法務/総務/人事、顧問・アドバイザー）の採用要件・L1〜L5レベル見極め、採用/労務/海外雇用コンプライアンスバー、等級・就業規則設計。 |
| **`legal-contract-skill`** | 企業法務・経済安保 | NDA、業務委託（フリーランス保護法）、SaaS/AI/DC利用規約、契約×デリバリー実態/TP整合チェック、外為法みなし輸出、知財/OSS、会社法機関・SOの検証。 |
| **`finance-procurement-skill`** | 税務・移転価格・購買 | 移転価格税制（FAR/DEMPE/ALP/便益性）、クロスボーダーIT/クラウド/DC/貿易税務（PE・源泉税・消費税・関税）、稟議、インボイス/電帳法、GPU/DC固定資産、SO税制チェック。 |
| **`security-isms-skill`** | セキュリティ・越境データ | 顧客セキュリティ審査回答（虚偽回答ゼロバー）、軽量ISMS/SOC2診断、AI非学習保証、越境データ移転（個情法28条）・再委託先管理。 |
| **`incident-ops-skill`** | 障害対応・権限管理 | 夜間/休日障害の顧客一次報告・個人情報漏えい法定報告ゲート・ポストモーテム・深夜労務ケア、入退社/契約終了時の即時権限剥奪・資産回収チェック。 |

### 使い方

`skills/` 配下の各フォルダをお使いの AI エージェントのスキルディレクトリ（例：`~/.agents/skills/` など）に配置し、自然言語で呼び出すだけです。

- 「`legal-contract-skill` でこの業務委託契約書のリスクと修正案を出して」
- 「`security-isms-skill` で顧客向けのセキュリティチェックシート回答ドラフトを作って」
- 「`incident-ops-skill` で夜間障害時の一次報告テンプレートと労務ケア手順を設計して」

---

## License

See [LICENSE](LICENSE).
