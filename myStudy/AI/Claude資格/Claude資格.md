# Claude資格 試験対策まとめ

> 2026-12-04 作成 ｜ 出典：Anthropic公式の発表記事（2026年7月23日）、Partner Academy のFAQと受験資格ページ

## 結論

Anthropic公式で確認できるClaudeの資格は**4つ**です（2026年7月23日発表）。Associate、Developer、Architect（Foundations）、Architect（Professional）の4つです。

ただし受験できるのは**Claude Partner Network（Claudeを顧客向けに導入する企業の制度）に加盟している組織の社員だけ**です。個人や、パートナーでない会社の社員は申し込めません。勤務先がパートナーかどうかを最初に確認する必要があります。

## 4資格の一覧

4つとも「役割別」の資格で、どの道も Foundations（基礎）レベルから始まる作りです。費用はパートナー割引前の米ドル価格です。

| 資格名（公式） | レベル | 対象者 | 主な範囲 | 費用 |
|---|---|---|---|---|
| Claude Certified Associate | Foundations | Claude案件に関わる人全般（コンサル、PM、業務・技術スタッフ） | Claudeの日常的・実務的な使い方 | $99 |
| Claude Certified Developer – Foundations | Foundations | Claudeでアプリを作るエンジニア | Claude API、ツール利用（tool use）、エージェント開発 | $125 |
| Claude Certified Architect – Foundations | Foundations | Claudeでエージェントシステムを設計・構築するソリューションアーキテクト | Claude Code、Claude Agent SDK、Claude API、MCPを使った設計判断 | $125 |
| Claude Certified Architect – Professional | 上級 | 大企業規模の導入を設計・主導する経験豊富なアーキテクト | 連携アーキテクチャ、ガバナンス、評価、大規模最適化 | $175 |

- Architect – Foundations は2026年6月30日に$99から$125へ値上げされています。
- Associate は発表記事では「Associate: Foundations」、FAQでは「Associate」と表記がゆれています。

## 4資格に共通する試験ルール

4つとも同じ形式で、120分・1,000点満点中720点で合格です。AZ-900と同じくPearson VUEで受けますが、日本語の試験はありません。

| 項目 | 内容 |
|---|---|
| 出題形式 | 選択問題と、シナリオ型の複数選択問題。資料持ち込み不可 |
| 時間 | 120分（着席時間は約135分） |
| 問題数 | 公式では未確認 |
| 合格点 | スケールスコア100〜1,000点のうち720点 |
| 受験方法 | Pearson OnVUE（自宅などでオンライン監督）または Pearson のテストセンター |
| 言語 | 英語のみ（試験も学習教材も） |
| 有効期限 | 合格から12か月。更新は Partner Academy 上の無料・監督なしの評価で行う。期限切れは定価で再受験 |
| 申込み | Anthropic Partner Academy で会社ドメインのメールでサインインし、クレジットカードで支払う。その後 Pearson の予約リンクが届く |
| 受験条件 | 18歳以上、政府発行の身分証明書 |
| 再受験 | 1回目不合格後14日、2回目後30日、3回目後90日待つ。12か月で最大4回、毎回定価（パートナー割引は適用） |
| 予約変更 | 24時間前までなら無料で変更・取消。それ以降は受験料没収 |
| 合格後 | Credly のデジタルバッジがメールで届く。スコアレポートに分野別の正答率が出る |
| 割引 | Registered 階層のパートナーは定価、Select / Preferred / Global Premier は50%引き |

以前あった練習試験は廃止されました。各資格の「試験ガイド」にサンプル問題があると FAQ に書かれていますが、ガイド自体は Partner Academy にサインインしないと見られませんでした。

## 各資格の詳細

公式が公開している出題範囲は、AZ-900のスキルアウトラインほど細かくありません。各分野の配分は公式ページでは確認できなかったため、ここでは公式の説明文だけをまとめています（非公式の配分は後ろの「非公式情報」に分けました）。

### Claude Certified Associate

- **対象:** Claudeを使う案件に関わる人全般。技術職に限りません。
- **範囲:** Claudeを日々の業務で実務的に使うこと（プロンプトの書き方、出力の確かめ方、使い分けなど）。
- **前提知識:** 公式に条件はなし。

### Claude Certified Developer – Foundations

- **対象:** Claudeを組み込んだアプリを作るエンジニア。
- **範囲:** Claude API、ツール利用、エージェント開発。
- **用語の補足:**
    - **Claude API:** HTTPでClaudeにメッセージを送り、返答を受け取る仕組み。AWSでいえばBedrockのInvokeModelに近い位置づけです。
    - **ツール利用（tool use）:** Claudeに「この関数を呼べる」と定義を渡し、Claudeが必要に応じて呼び出しを指示する仕組み。実際の関数実行はアプリ側が行います。
    - **エージェント:** Claudeがツール呼び出しと結果の確認を繰り返し、複数ステップの作業を自分で進める構成。

### Claude Certified Architect – Foundations

- **対象:** Claudeでエージェントシステムを設計・構築するソリューションアーキテクト。
- **範囲:** Claude Code、Claude Agent SDK、Claude API、Model Context Protocol（MCP）にまたがる基礎知識と、実案件でのトレードオフ判断。
- **前提知識:** 公式には「正式な前提条件はなく、最初に受けるのに自然な資格」とあります。
- **用語の補足:**
    - **Claude Code:** ターミナルやIDEで動くClaudeのコーディングエージェント。
    - **Claude Agent SDK:** Claude Codeと同じエージェントの仕組みを、自分のアプリに組み込むためのライブラリ。
    - **MCP:** 外部のツールやデータ（Slack、DB、社内APIなど）をClaudeにつなぐための共通規格。つなぐ側を「MCPサーバー」として作れば、どのMCP対応クライアントからも使えます。

### Claude Certified Architect – Professional

- **対象:** 大企業規模のClaude導入を設計・主導する経験豊富なアーキテクト。
- **範囲:** 連携アーキテクチャ、ガバナンス、評価、大規模での最適化、責任ある運用。
- **Credlyに載っているスキル:** AI Governance、Context engineering、Enterprise Architecture、Evaluation & optimization、Integration Architecture、Risk Management、Solution Design、Stakeholder Management。
- **前提知識:** 正式な前提条件はなく、Foundationsの合格も必須ではありません。ただしFoundationsとは別試験で、自動で上位に切り替わることもありません。

## 受験資格の注意とパートナー外でできること

受験には、勤務先が Claude Partner Network に加盟していることが必要です。公式の受験資格ページには「パートナーでない組織の方は認定試験に登録できない」とあります。

- **勤務先がパートナーの場合:** 会社のメールアドレスで Partner Academy にサインインして申し込みます。ドメインが会社のパートナー登録に入っていないと弾かれ、追加には7〜10日ほどかかるとあります。
- **勤務先がパートナーでない場合:** 加盟は「顧客向けにClaudeを提供する組織」が claude.com/partners から申請するもので、個人で加盟する道は公式に書かれていません。
- **代わりにできること:** 一般公開の Claude Academy（無料）の講座を受けられます。講座末のクイズに合格すると修了証が出ますが、これは認定資格ではありません。

公式は「今後一般にも開放する」とは書いていません。

## 学習リソース

試験対策の公式講座は Partner Academy（パートナー専用）にあり、外からは中身を確認できませんでした。誰でも見られる無料講座は [Claude Academy](https://academy.claude.com/) と [Anthropic Academy の講座一覧](https://anthropic.skilljar.com/) にあり、範囲と重なるものを資格ごとに並べました（講座名は英語のまま）。

| 資格 | 範囲と重なる無料講座 |
|---|---|
| Associate | Claude 101、AI Fluency: Framework & Foundations、AI Capabilities and Limitations |
| Developer – Foundations | Claude Platform 101、Building with the Claude API、Introduction to Model Context Protocol |
| Architect – Foundations | Claude Code 101、Claude Code in Action、Introduction to Model Context Protocol、Model Context Protocol: Advanced Topics、Introduction to agent skills、Introduction to subagents |
| Architect – Professional | 上の講座に加え、Claude with Amazon Bedrock、Claude on Google Cloud（クラウド連携の観点） |

公式の発表記事は、エージェント開発の参考として [Building agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk) を紹介しています。

## 非公式情報（参考）

ここは公式で裏付けが取れていない情報です。勉強の目安にはなりますが、受験前に公式の試験ガイドで確かめてください。

- **5つ目の資格:** 非公式の対策サイト（Preporato など）は「Claude Certified Developer – Professional が2026年11月17日に追加され、全5資格」と書いています。2026年12月4日に読んだ公式ページ（発表記事、FAQ、受験資格ページ）にはこの資格の記載がありませんでした。
- **問題数:** 同じサイトでは 53〜70問程度とされ、12月7日から一部の試験が70問に変わると書かれています。
- **略称:** 対策サイトでは CCAO-F（Associate）、CCDV-F（Developer）、CCA-F（Architect Foundations）、CCAR-P（Architect Professional）と呼ばれています。

Architect – Foundations の出題配分（Preporato 記載、非公式）:

| 分野 | 配分 |
|---|---|
| Agentic Architecture & Orchestration | 27% |
| Claude Code | 20% |
| Prompt Engineering | 20% |
| Tool Design & MCP | 18% |
| Context Management & Reliability | 15% |

他の3資格の配分も [同じ記事](https://preporato.com/blog/claude-certifications-complete-guide-2026) に載っています。

## 出典（2026年12月4日に確認）

公式:

- [Four role-based certifications for the people who put Claude to work for customers](https://www.claude.com/blog/four-role-based-claude-certifications)（2026年7月23日の発表記事。[日本語版ページ](https://claude.com/ja/resources/articles/four-role-based-claude-certifications)は本文が英語のまま）
- [FAQ - Certifications - Anthropic Partner Academy](https://anthropic-partners.skilljar.com/page/faq-certifications)（形式、合格点、費用、有効期限、再受験）
- [Who can take a Claude certification exam](https://anthropic-partners.skilljar.com/page/certification-eligibility)（受験資格）
- [Claude Certified Architect – Foundations Certification](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)（範囲）
- [Claude Certified Architect - Professional（Credly）](https://www.credly.com/org/anthropic/badge/claude-certified-architect-professional)（対象者とスキル）
- [Claude Academy](https://academy.claude.com/)、[Anthropic Academy Courses](https://anthropic.skilljar.com/)（無料講座）

非公式:

- [Claude Certifications: All Five Anthropic Exams Compared](https://preporato.com/blog/claude-certifications-complete-guide-2026)（5つ目の資格、問題数、出題配分）
