---
marp: true
theme: default
size: "16:9"
paginate: true
lang: ja
title: AI Update 2026.12 — AIが数学を変え、セキュリティを変える
description: リーマン予想の証明発表、Gemini 4、暗号技術への影響、Codex Daybreak。
header: AI UPDATE / 2026.12
footer: 2026-12-04 時点 ｜ チーム共有
style: |
  section {
    background-color: #f7f9fc;
    background-image: linear-gradient(90deg, #173451 0%, #173451 76%, #129d94 76%, #129d94 100%);
    background-repeat: no-repeat;
    background-size: 100% 7px;
    color: #172b41;
    font-family: "Noto Sans CJK JP", "Yu Gothic", "Meiryo", sans-serif;
    font-size: 27px;
    line-height: 1.55;
    padding: 70px 72px 68px;
    justify-content: center;
    letter-spacing: 0.01em;
  }
  h1 {
    color: #173451;
    font-size: 41px;
    line-height: 1.3;
    letter-spacing: -0.025em;
    margin: 0 0 28px;
    border: 0;
  }
  h2 { color: #087e78; font-size: 31px; line-height: 1.35; margin: 20px 0 16px; }
  h3 { color: #173451; font-size: 25px; margin: 20px 0 10px; }
  p { margin: 12px 0; }
  strong { color: #087e78; font-weight: 700; }
  a { color: #126d9a; text-decoration: none; }
  ul, ol { padding-left: 1.3em; margin: 12px 0; }
  li { margin: 8px 0; }
  li > p { margin: 0; }
  blockquote {
    border-left: 5px solid #129d94;
    background: #eaf2f5;
    color: #173451;
    padding: 14px 22px;
    margin: 24px 0 0;
    font-size: 28px;
    font-weight: 600;
  }
  blockquote p { margin: 0; }
  table {
    width: 100%;
    display: table;
    font-size: 23px;
    line-height: 1.45;
    border-collapse: collapse;
    margin: 18px 0;
  }
  th { background: #173451; color: #ffffff; font-weight: 600; }
  td, th { border: 0; border-bottom: 1px solid #d5dfe9; padding: 12px 16px; }
  tr:nth-child(2n) { background: #edf2f7; }
  tr:nth-child(2n+1) { background: #ffffff; }
  td strong { color: #087e78; }
  code { background: #e6edf3; color: #173451; font-size: 0.83em; padding: 0.12em 0.3em; }
  header { top: 27px; left: 72px; color: #64758a; font-size: 14px; letter-spacing: 0.12em; }
  footer { bottom: 22px; left: 72px; right: 92px; color: #66778a; font-size: 13px; letter-spacing: 0; }
  section::after { right: 35px; bottom: 20px; color: #66778a; font-size: 15px; }
  section.cover, section.takeaway {
    background-color: #10283f;
    color: #ecf3fa;
    background-image: linear-gradient(90deg, #129d94 0%, #129d94 25%, #27465f 25%, #27465f 100%);
  }
  section.cover h1 { color: #ffffff; font-size: 56px; line-height: 1.45; margin-bottom: 30px; }
  section.cover h2 { color: #63d3c8; font-size: 26px; font-weight: 500; }
  section.cover p { color: #b8cbdb; font-size: 23px; }
  section.cover header, section.cover footer, section.cover::after,
  section.takeaway header, section.takeaway footer, section.takeaway::after { color: #9eb5c9; }
  section.takeaway h1 { color: #ffffff; font-size: 46px; }
  section.takeaway strong { color: #63d3c8; }
  section.takeaway blockquote { background: #1c3a53; color: #ffffff; }
  section.compact { font-size: 25px; }
  section.compact table { font-size: 21px; }
  section.compact td, section.compact th { padding: 10px 13px; }
  section.metric h2 { font-size: 57px; line-height: 1.25; letter-spacing: -0.03em; }
  section.references { font-size: 20px; line-height: 1.45; }
  section.references h1 { font-size: 35px; margin-bottom: 20px; }
  section.references table { font-size: 18px; line-height: 1.4; }
  section.references td, section.references th { padding: 9px 12px; }
  section.references p { font-size: 18px; color: #64758a; }
---

<!-- _class: cover -->
<!-- _paginate: false -->

# AIが数学を変え、
# セキュリティを変える

## Claude × Gemini 4 × 暗号技術 × Codex Daybreak

2026年12月 ｜ チーム向け技術情報共有

<!--
本日は4つの話題を紹介します。共通するテーマは、AIが既存の知識を利用するだけでなく、新しい知識を発見し、従来の安全性の前提まで変え始めていることです。発表は約12〜15分を想定しています。情報は2026年12月4日時点の公開情報です。
-->

---

# 今月の4つのトピック

| Topic | 何が起きたか |
|---|---|
| 01 / Claude | 167年来のリーマン予想に対する形式証明が発表された |
| 02 / Google | Gemini 4シリーズで最先端モデル競争の先頭集団に |
| 03 / Cryptography | AIによる暗号研究の進展を背景に8社がPQC移行を要請 |
| 04 / Daybreak | AIによる脆弱性の発見・検証・修正を開発工程へ |

> AIの価値は「回答する能力」から「発見し、検証する能力」へ。

<!--
個別には数学、モデル競争、暗号、開発ツールの話ですが、いずれもAIが問題解決そのものを担うようになったという流れの一部です。
-->

---

# 01 / リーマン予想とは何か

- **1859年**：Bernhard Riemannが提唱。素数の分布を理解するための重要な予想
- リーマンゼータ関数の非自明な零点は、すべて実部が1/2の直線上にあるという主張
- ミレニアム懸賞問題の一つ。賞金は100万米ドル

**素数の分布 → ゼータ関数 → 分布の誤差の理解**

> 素数の規則性をより深く理解するための、数学の根本的な問題。

参考：[Clay Mathematics Institute](https://www.claymath.org/millennium/Riemann-Hypothesis/)

<!--
数学の詳細を理解する必要はありません。素数がどのように分布するかという問題が、複素数の世界にある関数の零点と関係しているという点が重要です。何兆個の例で成立しても、無限にある対象すべての証明にはなりません。
-->

---

<!-- _class: compact -->

# Claudeとの共同研究で証明を発表

| 日付 | 進展 |
|---|---|
| 8月10日 | Claudeが関連する既存の下限を41.6%から67.2%に改善 |
| 11月20日 | Anthropic所属の数学者 Levent Alpöge がClaudeとの共同研究によるRH・Dirichlet L関数に対するGRHの形式証明を発表 |
| 11月25日 | 約1,700万行の初版を基に、約7.6万行の短縮版を公開 |
| 11月26日 | 独立した検証で短縮版が複数の証明チェッカーを通過 |

**現状：機械検証は大きく前進。数学者による理解・査読と正式認定は別段階。**

参考：[Nature（11/23更新）](https://www.nature.com/articles/d41586-026-03812-7) / [独立検証：University of Waterloo](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)

<!--
8月の結果は証明そのものではなく、零点のうち条件を満たす割合の下限を改善したものです。11月20日には数学者がClaudeと共同で証明を発表しました。Leanという定理証明支援系を用いた形式証明であり、自然言語による説明だけではありません。短縮版に対して独立検証が行われ、定理の文が本来の主張に一致することも確認されています。ただし、数学界全体での正式な解決認定とは区別します。同日には人間による別の証明主張も発表されました。
-->

---

# なぜこのニュースが重要なのか

## 「もっともらしい回答」から「検証できる成果」へ

**仮説の生成 → 文献・理論の探索 → 証明の構築 → Leanによる検証**

- 生成AIは候補を作る。形式検証器は論理的な成立を確認する
- 検証可能な成果物なら、人間がAIの回答を信じる必要はない
- ソフトウェア開発でも、テスト・静的解析・形式手法との組み合わせが重要になる

> AIの性能向上だけでなく、検証の仕組みが成果の信頼性を支える。

<!--
Leanは型理論に基づき証明項をチェックするツールです。通常の単体テストは有限個のケースを確認するのに対し、形式証明は定義や仮定のもとで定理が論理的に成立するかを検証します。形式証明でも仕様の取り違えや実装との対応は別問題です。私たちの仕事では、AIのコードを無条件に信頼するのではなく、検証可能な仕組みを持つことが示唆になります。
-->

---

# 02 / Googleのカムバック

## Transformerの生みの親が、再び最前線に

| 年 | 主な出来事 |
|---|---|
| 2017 | Googleの研究者らが Attention Is All You Need を発表 |
| 2022 | ChatGPTの登場により生成AIの製品競争が急拡大 |
| 2026年9〜11月 | Gemini 4 Argon / Carbon / Hydrogen / Neonへと展開 |

- Attention自体は以前から研究されていた。Googleの功績はAttentionを中核とするTransformerの提案
- 研究・TPU・クラウド・製品群を持つGoogleが、推論・エージェント競争でも存在感を強めた

参考：[Google Research (2017)](https://research.google/pubs/attention-is-all-you-need/) / [Gemini 4](https://deepmind.google/models/gemini/)

<!--
現在のLLMの基盤となっているTransformerを2017年に発表したのはGoogleの研究者らです。Attentionという概念自体をGoogleが最初に発明したという意味ではありません。Googleはその後も研究・製品開発を続けていましたが、ChatGPT登場後にはOpenAIやAnthropicの存在感が特に強まりました。Gemini 4はGoogleが再び先頭集団にいることを示す一つの材料です。カムバックは私の評価で、すべての用途で首位という意味ではありません。
-->

---

<!-- _class: compact -->

# Gemini 4はどこまで強いのか

**Gemini 4 Neon（11月18日発表）**：能力と処理効率を重視する最先端クラスのモデル

| 評価指標 | Gemini 4 Neon | Claude Opus 5.5 | GPT-6.2 Sol |
|---|---:|---:|---:|
| AA Intelligence Index v5.0.1 | **61** | 59 | 57 |
| Terminal-Bench 4.1 | 65.2% | **65.8%** | 61.5% |
| AutomationBench | **56.3%** | 42.5% | 41.3% |
| GraphWalks (長文処理) | **95.2%** | 66.8% | 80.1% |

Google DeepMindの公表値（2026年11月）。評価条件・ツール・コストは指標ごとに異なる。これだけで全モデルの優劣は決まらない。

参考：[Gemini 4 Neon Model Card](https://deepmind.google/models/model-cards/gemini-4-neon/)

<!--
注目は総合指標だけでなく、エージェントによる業務自動化と長文処理です。一方、ターミナル操作の評価ではClaudeがわずかに高く、用途による違いもあります。この表はGoogle公表値をそのまま比較しており、当チームの業務で再現された結果ではありません。AAはArtificial Analysisです。
-->

---

# Gemini 4：用途に合わせたモデル選択

| モデル | 主な位置付け |
|---|---|
| Carbon | 難易度の高い長時間の推論・研究・開発 |
| Neon | 複雑な日常業務で能力と処理効率を両立 |
| Hydrogen | 高頻度の日常的な処理を高速に実行 |

- Neonは最大100万トークンのコンテキストをサポート
- モデル単体の精度だけでなく、速度・料金・ツール連携・修正への追従性も競争軸に
- 実際の利用では、承認済みのモデルを対象業務で比較する

参考：[Gemini 4 Neon発表](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

<!--
Carbonは難しい長時間の作業向け、Neonは日常的な複雑な作業を効率よく処理するモデル、Hydrogenは高速処理向けです。既存の開発環境で利用できるモデルは契約や組織の設定によって異なります。モデルの評価には、レビュー修正回数や検証成功率、所要時間などの実務的な基準も必要です。
-->

---

# 03 / 数学の進歩が暗号技術に及ぼす影響

多くの暗号方式は、特定の数学的問題を解くことが現実的には難しいという前提に立っている。

| 対象 | 安全性に関係する主な前提 |
|---|---|
| RSA | 大きな整数の素因数分解の困難性 |
| ECC | 楕円曲線上の離散対数問題の困難性 |
| PQC（耐量子計算機暗号） | 格子問題など、方式ごとに異なる困難性 |

**AIによる数学・アルゴリズム研究 → 新たな計算法・解析手法 → 安全性評価の見直し**

リーマン予想の証明自体は、RSAの効率的な解読手法を意味しない。

<!--
暗号には、通信の機密性だけでなく、電子署名による本人性や完全性の確認も含まれます。新しい数学の定理が証明されただけでは暗号は破られません。安全性を揺るがすのは、実際の暗号方式に適用でき、現実的な計算資源で実行可能な攻撃手法が見つかる場合です。ただしAIが新しい数学的手法を探せるようになったことは、暗号方式の安全性評価を継続する必要性を高めます。
-->

---

<!-- _class: compact -->

# 暗号研究では、すでに具体的な進展がある

| 時期 | 公開された研究成果 |
|---|---|
| 7月28日 | Claudeによる候補署名方式HAWKとラウンド数を減らしたAESへの新たな解析 |
| 10月16日 | ClaudeがECDSAで用いる曲線パラメータの由来を解明 |
| 12月1日（豪州当局資料） | 格子暗号関連の理論研究4件を公開 |

- 既存システムの実用的な破壊が確認されたという意味ではない
- 12月の理論的攻撃は大規模量子計算を前提とし、標準化されたML-KEM・ML-DSAへの直接の実用的脅威ではない

参考：[Anthropic 7月](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) / [10月](https://www.anthropic.com/research/ecdsa-curve-origins) / [豪州ACSC](https://www.cyber.gov.au/blog/ai-and-the-future-of-cryptography)

<!--
7月のAESは通常のAESを破ったという話ではなく、ラウンド数を減らした研究対象についての成果です。10月のECDSAの研究も、由来が判明したという話で、署名を破ったわけではありません。12月の理論研究については豪州当局が整理を公表しています。AIの進歩により、これまで高い専門性と時間が必要だった研究が加速している点が共通します。
-->

---

<!-- _class: compact -->

# 12月2日 / 米政府とテック8社が共同声明

**Amazon / Anthropic / Apple / Cloudflare**
**Google / Microsoft / OpenAI / Oracle**

- NISTのPQC標準への移行を可能な限り早く進めるよう要請
- 米政府（ONCD・NSA・CISA）は現用暗号の安全性に関係する発見が報告されたと説明
- 一方で、現時点では直ちに広範な脅威になるとは評価していない
- 発見の具体的内容・影響範囲には未公表の部分がある

> 対応には時間がかかる。危機が実証されてから移行を始めるのでは遅い。

参考：[8社共同声明](https://openai.com/index/joint-statement-post-quantum-cryptography/) / [米政府声明](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) / [Reuters（12/3報道）](https://www.reuters.com/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/)

<!--
一次資料の日付は米国時間12月2日で、12月3日に広く報道されました。企業間の競争とは別に、暗号移行について8社が共通のメッセージを出した点が重要です。公表された格子暗号の論文と、政府が言及する未公表の発見が同一かどうかは確認できません。PQCへの移行は重要ですが、AIに対するあらゆる安全性を保証するものではありません。
-->

---

# 今後のセキュリティリスク：3つの層

| 層 | 想定される変化 |
|---|---|
| 暗号アルゴリズム | 新しい解析や計算法により安全性の前提が変化 |
| 認証・鍵管理 | パスワード漏えい、認証回避、鍵の不適切な管理がより問題に |
| アプリケーション | 脆弱性の発見・検証・攻撃準備のコストが低下 |

**予測：脆弱性の発見から対策までの時間的余裕が縮まる可能性がある。**

暗号方式の更新だけでなく、認証、実装、依存ライブラリ、運用の見直しが必要になる。

<!--
パスワードと暗号鍵は区別します。パスワードの強度は選び方や保存方式、MFA、試行制限などに左右されます。PQCに移行しただけで認証全体が安全になるわけではありません。今後のリスクが増えるというのは予測であって、すべての暗号がすでに破られたという事実ではありません。AIは防御側の解析も加速できるので、次のDaybreakにつながります。
-->

---

# 04 / OpenAI Daybreakとは？

AIを活用したサイバーセキュリティ製品群。Codexから利用できる機能も提供。

| Codex側の機能 | 役割 |
|---|---|
| Daybreak Defense Factory | コードの継続的なスキャン、脆弱性の調査、修正案の作成 |
| Daybreak Red Team | 許可を得た対象に対する高度なセキュリティ評価の支援 |

**脅威モデル → 脆弱性候補の発見 → 検証 → 修正案 → 人間のレビュー**

従来型のスキャナーを補完し、コードやシステム固有の文脈を踏まえて調査する。

参考：[OpenAI Daybreak](https://openai.com/index/daybreak-securing-the-world/) / [Codex Security](https://help.openai.com/en/articles/20001107-codex-security)

<!--
Daybreakは単一のモデル名ではありません。Defense Factoryはセキュア開発工程に組み込むための機能で、既存のスキャナーの指摘も調査できます。Red Teamは許可された対象への評価を支援する機能です。脆弱性候補の指摘だけでなく、実際に成立するか、どう直すかを検証する点が重要です。
-->

---

<!-- _class: compact -->

# Daybreak Blue と Red の違い

| | Standard | Blue | Red |
|---|---|---|---|
| 主な用途 | 通常の安全な開発・レビュー | 防御、脆弱性調査、修正検証 | 高度な許可済みセキュリティ評価 |
| 利用条件 | 通常の契約・設定 | 個人または組織の申請・承認 | 原則、承認された企業・組織 |
| モデル | 通常モデル | 一部モデルの防御業務向け制限を調整 | 対応モデルの制限調整・専用Cyberモデルへのアクセス |

- Blue / RedはTrusted Accessの区分。プラグイン名とは別
- GPT-6.2 Sol / AstraはBlueでは標準の制限。調整にはRedの承認・有効化が必要
- GPT-6 CyberはRedでも別途承認が必要

参考：[Daybreak Trusted Access（12/4確認）](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access)

<!--
BlueとRedは単なる弱いモデルと強いモデルという関係ではありません。用途、アクセスできるモデル、安全対策の調整範囲が異なります。例えば現在のGPT-6.2 SolとAstraではBlueだけでは標準の制限のままです。Blueは個人でも申請できますが、Redの個人向け通常申請はありません。承認は自動ではなく、利用時の有効化も必要です。クラウド製品内のBlueアクセスが他の製品やAPIにそのまま及ぶわけでもありません。
-->

---

# 開発・保守の現場で何ができるか

## 例：Java / Webアプリケーション

- **棚卸し**：TLS・証明書・署名・暗号ライブラリ・鍵管理の利用箇所を整理
- **調査**：依存関係のCVE、認証・認可、入力検証のレビュー
- **検証**：テスト環境で指摘事項を再確認し、修正と回帰テストを実施
- **準備**：PQC対応状況をベンダー情報で追跡し、方式を変更しやすい設計を検討

実施は承認されたツール・データ・環境の範囲内。AIの指摘だけで本番変更を決定しない。

<!--
すぐに暗号方式を独自実装したり置き換えたりする必要はありません。まず何に依存しているか把握することが重要です。JDK、アプリケーションサーバー、証明書や外部APIなども対象になります。Daybreakの導入自体は提案であり、利用可否は組織や顧客の承認と契約に依存します。未承認の外部サービスへコードや機密データを送らず、必要なら公開サンプルや自作コードで評価します。
-->

---

<!-- _class: takeaway -->

# まとめ

- **Claude**：未解決問題に対する検証可能な証明の発表
- **Google**：Gemini 4による最先端モデル競争の激化
- **暗号技術**：AIの数学能力の向上を踏まえたPQC移行の加速
- **Daybreak**：AIによる発見・検証・修正を防御側の力にする

> AIを使うだけではなく、AIが変える安全性の前提を理解し、検証する仕組みを持つことが重要。

<!--
今月のニュースを通じて伝えたいことは、AIを使った生産性向上だけを考える段階から、AIによって技術の前提が変わる可能性まで考える段階になったということです。開発者としては、ツールの活用とセキュリティの両方を継続して学ぶ必要があります。
-->

---

<!-- _class: references -->

# 参考資料 / 数学・モデル

| 資料 | 内容 |
|---|---|
| [Clay Mathematics Institute](https://www.claymath.org/millennium/Riemann-Hypothesis/) | リーマン予想の定義 |
| [Anthropic：8月10日](https://www.anthropic.com/research/riemann-zeta) | 関連する下限の改善 |
| [Nature：11月20日、23日更新](https://www.nature.com/articles/d41586-026-03812-7) | 証明の発表と学界の反応 |
| [University of Waterloo：独立検証](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) | Leanによる証明の検証結果 |
| [Google Research：2017年](https://research.google/pubs/attention-is-all-you-need/) | Transformerの原論文 |
| [Google DeepMind：Gemini 4](https://deepmind.google/models/gemini/) | モデル一覧 |
| [Gemini 4 Neon Model Card](https://deepmind.google/models/model-cards/gemini-4-neon/) | 比較評価の出典 |

公開情報確認日：2026年12月4日。将来予測および「カムバック」は発表者の解釈。

---

<!-- _class: references -->

# 参考資料 / 暗号・セキュリティ

| 資料 | 内容 |
|---|---|
| [Anthropic：暗号研究](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) | HAWK・ラウンド削減AESの研究 |
| [Anthropic：ECDSA](https://www.anthropic.com/research/ecdsa-curve-origins) | 曲線の由来の解明 |
| [豪州ACSC：AI and the future of cryptography](https://www.cyber.gov.au/blog/ai-and-the-future-of-cryptography) | 12月の理論研究と実用性の評価 |
| [米政府共同声明：12月2日](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) | 現状評価・官民連携 |
| [8社共同声明：12月2日](https://openai.com/index/joint-statement-post-quantum-cryptography/) | PQCへの移行要請 |
| [OpenAI：Daybreak](https://openai.com/index/daybreak-securing-the-world/) | 製品群の概要 |
| [Daybreak Trusted Access](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access) / [Codex Security](https://help.openai.com/en/articles/20001107-codex-security) | 利用条件・機能 |

製品仕様と利用条件は変更される可能性があるため、導入時に再確認する。
