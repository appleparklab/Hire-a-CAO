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
| **`virtual-cao`** | Orchestrator | Coordinates all back-office domains end-to-end with compact, legally sound specifications and verification loops. |
| **`hr-skill`** | HR & Recruiting | Full-company hiring & L1–L5 leveling rubrics (Tech/SRE/AI, PdM/EM/TPM, Marketing/Sales/BizDev/CS, Finance/CFO/Accounting PM, Legal/HR, Advisors), scorecards, grading, and work rules. |
| **`legal-contract-skill`** | Legal & Compliance | NDA, contractor agreements, SaaS/AI terms, IP/OSS attribution, export control (FEFTA deemed export), and corporate governance / stock options. |
| **`finance-procurement-skill`** | Finance & Procurement | Approval workflows (Ringi), expense & invoice compliance, GPU/DC hardware procurement, fixed-asset thresholds, and contract ledgers. |
| **`security-isms-skill`** | Security & ISMS | Customer security questionnaire drafts, lightweight ISMS / SOC 2 gap assessments, no-training data guarantees, and generative AI usage policies. |
| **`incident-ops-skill`** | Incident & Access Ops | Night/holiday incident customer reporting, postmortems, late-night labor care, and onboarding/offboarding access lifecycle (PC, GPU, DC badge, VPN). |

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
| **`virtual-cao`** | 統括オーケストレーター | バックオフィス全領域を横断し、コンパクトかつ法務的に堅牢な仕様・検証ループで一気通貫実行。 |
| **`hr-skill`** | 人事・全職種採用・労務 | 全職種（テック/PM、マーケ/営業/BizDev/CS、財務/CFO/経理/経理財務PM、法務/総務/人事、顧問・アドバイザー）の採用要件定義、L1〜L5レベル見極め・スコアカード、等級・評価・報酬・就業規則設計。 |
| **`legal-contract-skill`** | 企業法務・経済安保 | NDA、業務委託（フリーランス保護法対応）、SaaS/AI 利用規約、知財/OSS 帰属、外為法みなし輸出、会社法機関・SO のリスク検出と修正案作成。 |
| **`finance-procurement-skill`** | 総務・経理・購買 | 稟議決裁フロー、出張・立替精算（インボイス/電帳法）、GPU/DC ハードウェア購買・固定資産管理、契約台帳・SO 税制要件の整理。 |
| **`security-isms-skill`** | セキュリティ・ISMS | 顧客セキュリティチェックシート回答ドラフト、軽量 ISMS/SOC2 ギャップ診断、顧客データ非学習保証・外部生成 AI 利用ルールの設計。 |
| **`incident-ops-skill`** | 障害対応・権限管理 | 夜間/休日障害の顧客一次報告・ポストモーテム・深夜労務ケア、入退社時の PC/GPU/DC 入館証/VPN 権限の付与・剥奪手順の設計。 |

### 使い方

`skills/` 配下の各フォルダをお使いの AI エージェントのスキルディレクトリ（例：`~/.agents/skills/` など）に配置し、自然言語で呼び出すだけです。

- 「`legal-contract-skill` でこの業務委託契約書のリスクと修正案を出して」
- 「`security-isms-skill` で顧客向けのセキュリティチェックシート回答ドラフトを作って」
- 「`incident-ops-skill` で夜間障害時の一次報告テンプレートと労務ケア手順を設計して」

---

## License

See [LICENSE](LICENSE).
