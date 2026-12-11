# AIの発見能力と、主要モデルの個性

## 研究・開発・セキュリティはどう変わるか

2026年12月11日 チーム共有用資料  
情報確認：2026年12月11日午前（日本時間）

AIの進歩を見るときは、「難しい問題を解けるか」に加えて、「人とどう協働するか」「成果を実際の仕事にどうつなげるか」も重要になる。今回は、数学の発見、主要モデルの使い心地、暗号とセキュリティを通して、この変化を考える。

1. Claudeとリーマン予想
2. Transformerを生んだGoogleと、Gemini 4のカムバック
3. GPT・Claude・Geminiの現役主要モデルと使い分け
4. 数学的発見が暗号技術に与える影響
5. Codex DaybreakとBlue / Redの違い

## 1. Claudeとリーマン予想：AIが生んだ証明を、人間が理解する

### 何が起きたのか

リーマン予想は、素数の分布を理解するうえで重要な問題である。リーマンゼータ関数の「非自明な零点」が、すべて実部1/2の直線上にあると主張する。1859年に提起され、Clay Mathematics Instituteのミレニアム懸賞問題に選ばれた。[S03]

**2026年11月20日、数学者Levent Alpöge氏は、Claudeとの研究で得られたリーマン予想と、Dirichlet L関数に対する一般化リーマン予想の証明を発表した。** Leanという証明支援系で書かれた形式証明として公開されている。[S02]

形式証明では、定理と証明の各段階を機械が検証できる形で記述する。自然言語で説得力のある説明を生成することより、論理的なつながりを厳密に確かめられる点に特徴がある。

### 証明の検証と、人間による理解

| 日付 | 出来事 |
|---|---|
| 11月20日 | Alpöge氏とClaudeによる証明が発表された |
| 11月25〜26日 | 約7.6万行の短縮版が公開され、定理の文の照合と複数の独立した検証器によるチェックを通過した |
| 12月4日 | Clay Mathematics Instituteが歴史的重要性を認める声明を公表した |
| 12月9日 | Michael Rubinstein氏による265ページの解説稿が改訂された |

出典：[S01] / [S02]

Clayは、今後の厳密な人間の理解と、それに基づく広い受容を重視している。**賞の最終認定・授与を発表した段階ではない。** また、265ページの解説稿も完成した独立の証明ではなく、中心となる不等式を13の条件に還元し、一部の根拠をLeanの証明に依存している。[S01] / [S02]

### この話から考えられること

AIが見つけた結果を機械で検証し、その構造を人間が学ぶ、という研究の形が具体化している。「正しいと確かめられること」と「なぜ成り立つのかを理解し、別の問題へ応用できること」は、それぞれ価値を持つ。

開発でも、テストの通過、仕様の妥当性、設計の理解、保守のしやすさを分けて見る必要がある。ただし、通常の単体テストと数学の形式証明では、保証できる範囲が異なる。

### 口頭説明

> 今回、Claudeは数学者とともに、長年の難問に対する形式証明を生み出しました。さらに興味深いのは、検証された証明を、人間が読んで理解できる数学にする作業が続いていることです。AIから人間が学ぶという研究の形が、具体的に見えてきました。

## 2. Transformerを生んだGoogleと、Gemini 4のカムバック

### Googleの歴史的な位置付け

Googleの研究者らは、2017年の論文「Attention Is All You Need」でTransformerを提案した。現在の生成AIにつながる重要な基盤技術である。Attentionにはそれ以前の研究もあり、Bahdanauらの2014年の機械翻訳研究などが先行している。[S04] / [S05]

そのGoogleが、Gemini 4で主要な選択肢として存在感を強めている。ここでいう「カムバック」は、公開された性能と実際の使用感を踏まえた発表者の評価である。

### Gemini 4は、用途の異なる複数のモデルで構成される

| モデル | 主な役割 |
|---|---|
| **Gemini 4 Carbon** | 最も難しい長時間の推論、設計、研究 |
| **Gemini 4 Neon** | 複雑なコーディングや分析で、能力と処理効率を両立 |
| **Gemini 4 Hydrogen** | 日常のコーディングやAgent処理を高速に実行 |

Neonは11月18日発表。Googleは、Carbonを難問向け、Hydrogenを高速処理向けとし、その間で深さと効率を両立するモデルとしてNeonを位置付けている。[S06] / [S19]

### 公開評価で見える競争力

| 指標 | Gemini 4 Neon | Claude Opus 5.5 | GPT-6.2 Sol |
|---|---:|---:|---:|
| AA Index v5.0.1 | 61 | 59 | 57 |
| Terminal-Bench 4.1 | 65.2% | 65.8% | 61.5% |
| AutomationBench | 56.3% | 42.5% | 41.3% |

出典は**Googleが2026年11月の評価として公表したモデルカード**。この表は同資料に掲載されたモデル間の比較であり、各社の全モデルを含む総合順位ではない。推論・開発・業務処理のそれぞれで、Gemini 4が競争力を持つことを示す材料として読む。[S06]

### モデルから、仕事を実行する環境へ

12月9日、Googleは企業向けGemini agentの提供範囲を世界へ拡大した。Jira、Microsoft 365、Google Workspaceなどに接続し、クラウド上で継続して作業する構成を示している。定型業務を担う専用Agent「minis」もプレビューとして順次展開される。[S07]

開発者にとっては、コードの回答精度に加えて、チケットの確認、関連資料の参照、修正、検証までつなげられるかが選択のポイントになる。

### 口頭説明

> Transformerを生んだGoogleが、Gemini 4で強い存在感を取り戻しています。私の使用感でも、会話やマルチモーダルに加えて、コードや論理的な問題解決を任せやすくなりました。モデルの能力と、それを実際の業務につなぐ環境がそろってきたことが、今回のカムバックの意味だと考えています。

## 3. GPT・Claude・Gemini：現役主要モデルと、使って感じる違い

### 3.1 現役主要モデルの整理

2026年12月11日時点の主な汎用モデルを、用途別に整理する。利用できるモデルは、契約・製品・組織設定によって異なる。

| 系列 | 難問・大規模な仕事 | 日常の主力 | 高速・軽量な処理 |
|---|---|---|---|
| **GPT** | **GPT-6.2 Astra**：難しい推論、実装、専門業務 | **GPT-6.2 Sol**：日常のコーディングとAgent処理 | **GPT-6.1 Terra**：視覚推論、画面操作、自然な文章。**GPT-6 Luna**：範囲を絞った大量処理 |
| **Claude** | **Fable 5.2**：一般提供される技術分野の最上位 | **Opus 5.5**：複雑な実装・知識労働。**Sonnet 5.5**：範囲が明確な作業と速い反復 | **Haiku 5.5**：要約、分類、補助Agentなど |
| **Gemini** | **Gemini 4 Carbon**：長時間の難しい研究・開発 | **Gemini 4 Neon**：複雑な開発・分析で能力と効率を両立 | **Gemini 4 Hydrogen**：高速な日常処理 |

出典：[S14] / [S16] / [S17] / [S18] / [S19]

Anthropicは、日常のコーディング・知識労働ではOpus 5.5から始めることを推奨している。Fable 5.2は、より難しい技術課題を任せる選択肢になる。MythosやGPTのCyber系など、特別な承認を要する専用モデルは、この汎用モデル比較とは分けて考える。[S14] / [S16]

### 3.2 私の使用感：得意なことと、一緒に働きやすいこと

**以下は発表者の継続利用に基づく評価で、中心となるのはGPT-6.2 Astra / Sol、ClaudeのOpus / Sonnet / Fable、Gemini 4である。** 公式の能力説明と、実際に使って感じる読みやすさ・先回り・創造性を分けて整理する。

| 観点 | GPT | Claude | Gemini |
|---|---|---|---|
| **バックエンド・複雑なロジック** | 私の利用では最も頼れる。条件を詰め、実装や検証を積み上げる仕事の第一候補 | コード能力が高く、設計から実装まで広く任せやすい | Gemini 4で強い選択肢に。バックエンドや論理的な課題も十分に任せられる |
| **説明の読みやすさ・進め方** | 情報密度が高すぎて理解に負担がかかる。指示の字面に忠実で、背景の探索や一歩先の提案が少なく感じる | 意図をくみ取り、整理して提案する点がよい。会話しながら完成形に近づけやすい | やり取りが自然で、相談や発想の展開を続けやすい |
| **創作・人文・言葉のニュアンス** | 論理的な整理に比べ、発想の広がり、文学的な表現、人間らしい機微に物足りなさがある | 文章、構成、創意のバランスがよい | 私には最も強みを感じる領域。文学性や感情を含む表現が自然 |
| **フロントエンド・視覚デザイン** | 実装の整合性は頼れるが、初稿の美意識や表現では他を選びたくなることがある | 特に優れていると感じる。見た目、使いやすさ、コードを一体で仕上げやすい | 視覚情報を扱う力は強い。画面の仕上がりの好みはClaudeに寄る場面もある |
| **日常の対話・マルチモーダル** | 実務的な問題解決には強いが、幅広い相談相手としては硬く感じる | 知性、自然さ、実務能力がよく両立している | 私の利用では最も自然。文章・画像・音声などを交えた対話や、人と話すような感覚に強みがある |

#### GPT：頼れるエンジニア・研究者。ただし、理解する側の負担が大きい

GPTは、バックエンドの実装、複雑な条件の整理、ロジックの検討で最も信頼している。公式にも、Astraは難しい専門業務や科学研究、Solは実際のコードベースの改修での改善が説明されている。[S15]

一方、日常の使用感では、正しい情報が詰め込まれていても、説明を理解するために何度も読み直すことがある。依頼を文字どおりに処理する傾向もあり、「目的を達成するために、必要なことを自分から調べて進めてほしい」という期待との間に差を感じる。

そのため、**非常に頼れるプログラミングや理系研究の道具という印象が強まり、生活や仕事全般を任せる秘書・アシスタントとしての賢さは感じにくくなっている**、というのが私の実感である。

#### Claude：コード、表現、完成品の質がそろったバランス型

Claudeは、GPTに物足りなさを感じる意図の理解、創意、文章の自然さを補いながら、コード能力も高い。フロントエンドや資料では、単に動くものから、見た目と使いやすさが整ったものまで仕上げやすい。

私には、**GPTの実装・論理面の強さと、Geminiの表現・対話面の強さを、バランスよく備えたモデル**に見える。曖昧な要望を相談しながら形にする作業では、特に任せやすい。

AnthropicもSonnet 5.5について、日常的な開発に加え、整った文書・スライド・表計算やデザインを強みとして説明している。[S17]

#### Gemini：自然な対話と表現に、開発能力が追い付いてきた

Geminiは、文学的な文章、感情や文脈を含むやり取り、人と話しているような自然さ、マルチモーダルを交えた相談で、最も強みを感じる。

Gemini 4では、バックエンド、ロジック、コーディングも強くなった。**人とやり取りする自然さと、実務をこなす能力が両立し、汎用アシスタントとして魅力の大きい選択肢になった**と考えている。Neonの公式説明でも、自然で直接的な文章、複雑な開発・分析、複数段階の業務処理が重視されている。[S19]

### 3.3 公開されている利用者の評価や体験談にも、似た傾向がある

- **EveryのGPT-6.2初期評価**は、範囲が明確な仕事を効率よく処理する点を評価する一方、判断と最後まで進める力に物足りなさを指摘している。ここでは公開部分の記述を参照した。[S21]
- **RedditのCodex利用者の投稿**には、GPT-6.2の回答を理解するために何度も聞き直す必要がある、という具体的な報告がある。同じスレッドにはSolの文章を高く評価する反応もある。[S22]
- **Peter Yang氏のNeon / Opus 5.5 / Carbon比較**では、デザインや3D制作ではOpusを好み、文章ではNeonを僅差で選んでいる。Neonは文章・会話・日常の相談でOpusに並ぶと評価する一方、助言のバランスはOpusをやや好むとしている。[S20]

これらは個々の実測や経験であり、コミュニティ全体の統一見解ではない。ただし、能力の高さと、文章の読みやすさ、判断の仕方、成果物の好みが別々に評価されていることが分かる。

### 3.4 仕事への当てはめ方

私なら、まず次のように選ぶ。

| 任せたい仕事 | 最初に選ぶモデル |
|---|---|
| 複雑なバックエンド、ロジックの検証、難しい技術調査 | **GPT** |
| 要件を相談しながら、画面・コード・資料を完成品へ仕上げる | **Claude** |
| 言葉の表現、創作、幅広い相談、画像や音声を交えた対話 | **Gemini** |

実際の使い心地には、モデル本体に加えて、ChatGPT / Claude / Geminiのアプリや、Codex / Claude Code / Antigravityの設定、接続ツール、実行権限も影響する。自発的な提案や探索の差を見るときは、この実行環境の違いも含めて考える。

### 口頭説明

> 私の感覚では、GPTは一番頼れるエンジニアや研究者ですが、説明が難しく、期待する一歩先まで進んでくれないことがあります。Claudeはコード、文章、デザインのバランスがよく、相談から完成まで任せやすい。Geminiは会話や表現の自然さが特に強く、Gemini 4で開発能力も追い付いてきました。難問を解く力と、一緒に働きやすさの両方で見ると、三者の違いが分かりやすいと思います。

## 4. 数学的発見と暗号技術：安全性の前提が変わる速さに備える

### AI企業による共同声明

**12月2日付の共同声明**は、NISTの耐量子計算機暗号（Post-Quantum Cryptography、PQC）への移行を早めることを支持している。12月11日時点で、Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracleの9社が名を連ねている。[S08]

**12月5日、AnthropicとOpenAIは、未公開モデルの評価中に、インターネットを保護する一部の暗号技術の数学的弱点を、それぞれ発見したと説明した。** 両社は、NISTのPQC標準に影響せず、現時点で一般利用者への差し迫った脅威ではないとしながら、自社システムのPQC移行を数年先から**2027年上半期**へ前倒しするとした。重要なシステムはさらに早く移行する。[S09]

### 数学の進展と、実際の解読能力は分けて考える

| 話題 | 確認できる内容 |
|---|---|
| リーマン予想の証明 | 素数の分布に関する重大な数学的成果。これだけでRSAを実用的な時間で解読する手法が得られるわけではない |
| 12月初めに公開された格子暗号の研究 | 豪州ACSCは、大規模な量子計算と非現実的な計算量を要し、ML-KEM・ML-DSAにそのまま高速化を適用できるものではないと説明 [S10] |
| Anthropic・OpenAIが説明した発見 | 両社は上記の格子暗号論文とは無関係だと明示。具体的な方法や正確な発見時期は公開していない [S09] |

公開情報から、特定の鍵長のRSAや、インターネットの暗号全体がすでに実用的に破られた、とまでは言えない。注目点は、AIによる数学的発見が、企業の移行日程を変える理由になったことである。

### なぜ、開発チームにも関係するのか

ここからは、公開情報を踏まえた見通しである。AIによって数学・アルゴリズムの探索と、ソフトウェアの脆弱性発見がともに進むと、暗号方式、実装、鍵管理、運用を同時に見直す場面が増える可能性がある。

| 安全性を支える部分 | 影響を考える対象 |
|---|---|
| **数学・アルゴリズム** | 困難だと考えていた問題の解法、必要な計算量、鍵長の評価 |
| **実装** | ライブラリ、プロトコル処理、依存部品、サーバー製品 |
| **鍵と信頼** | 鍵交換、証明書、電子署名、ソフトウェア更新の真正性 |
| **移行と運用** | 長期保管データ、更新できない機器、古い構成との互換性 |

Java / Webシステムなら、TLS、署名・鍵交換、利用ライブラリ、JDKやサーバー製品の対応状況を把握することが出発点になる。暗号方式を入れ替えられる設計や、更新手順を確保しておくことに価値がある。

### 口頭説明

> 数学の進歩が、すぐにすべての暗号の解読につながるわけではありません。ただ、AIが見つけた数学的弱点を受けて、実際に移行計画を前倒しする企業が出ています。これからは安全性を支える前提が変わる速度と、私たちがシステムを更新する速度の両方が重要になると思います。

## 5. Codex Daybreak：防御の仕事と、Blue / Redの違い

### Daybreakで何ができるのか

DaybreakはOpenAIのサイバーセキュリティ製品群で、CodexのDaybreakプラグインには次の機能が含まれる。[S11]

| 機能 | 主な役割 |
|---|---|
| **Defense Factory** | コードの継続スキャン、検出内容の調査、レビュー用の修正案の準備 |
| **Red Team** | 許可されたセキュリティ評価の支援 |

### Blue / Redは、Trusted Accessの区分

Blue / Redは、対応モデルでの拒否の調整や、専門モデルへのアクセスに関係する区分である。Defense Factory / Red Teamという機能名とは、別の整理になる。[S11]

| 区分 | 主な用途 | 利用条件の要点 |
|---|---|---|
| **Standard** | セキュア開発、コードレビュー、修正支援 | 通常の安全対策 |
| **Blue** | 脆弱性の調査、インシデント対応、修正検証 | 個人・組織が申請可能。拒否の調整はモデルによる |
| **Red** | 高度な許可済み評価、管理された脆弱性研究 | 組織向けの招待制。追加の審査・要件がある |

モデル別に押さえたい点：[S11]

- **GPT-6.2 Astra / Solは、Blueでは標準の安全対策。** 拒否の調整には、Redの承認と対象リクエストでの有効化が必要。
- **GPT-6 Cyberは、Redとは別にモデル単位の承認が必要。**
- 個人のBlue承認は、ChatGPTアカウントでログインするCodex向け。APIアクセスを自動的に含まない。

12月14日からは、RedのChatGPT / ChatGPTログインのCodexでのリクエストと、Red APIキーの作成に、フィッシング耐性のあるMFAまたはSSOが求められる。SMSや認証アプリのワンタイムコードは、この要件を満たさない。[S12]

### 実例：.NETのNemesIISへの対応

12月8日公開の事例では、Searchlight Cyberの研究者がCodexとDaybreakを使い、Windows上の.NETに関係する脆弱性を発見した。共通部品を使うExchange ServerやSharePoint Serverへの影響も調べている。[S13]

管理された実験環境では、対象のExchangeで認証なしのリモートコード実行を確認した。一方、SharePointではサイト内容を追加・編集できるアカウントが必要だった。Codexは、製品・設定ごとの分析や、暫定的な防御策のテストにも使われた。Microsoftは更新を公開している。[S13]

### 開発・保守の仕事への示唆

同じ共有部品を使っていても、製品や設定によって影響と攻撃条件が変わる。AIは、その影響調査や修正の検証を支援できる。

活用効果を見るなら、検出件数に加え、再現確認にかかった時間、影響範囲を特定する速さ、修正して検証を終えるまでの時間が重要になる。

### 口頭説明

> Daybreakは、脆弱性を探し、影響を調べ、修正につなげるための仕組みです。BlueとRedは、その作業で使うモデルやアクセスの区分です。NemesIISの事例では、発見に加えて、製品や設定ごとの影響調査まで支援している点が、保守の仕事につながると感じます。

## おわりに

AIによる発見が、研究の進め方とシステムの安全性に影響し始めている。同時に、主要モデルの違いは、推論やコードの得点だけでは捉えきれない。

**何を解けるか、どれだけ理解しやすく協働できるか、成果を検証して実際の仕事に届けられるか。** この三つを見ながら、仕事に合うモデルと使い方を選んでいきたい。

## 出典

確認日：2026年12月11日。モデル一覧・製品ヘルプは確認時点の仕様。S20〜S22は、本人による評価や利用体験として参照している。

| ID | 資料 |
|---|---|
| S01 | [Clay Mathematics Institute — Millennium Prize Problems Update（12/4）][S01] |
| S02 | [Michael Rubinstein / University of Waterloo — Alpöge/Claude proof（検証記録・12/9改訂解説稿）][S02] |
| S03 | [Clay Mathematics Institute — Riemann Hypothesis][S03] |
| S04 | [Google Research — Attention Is All You Need（2017）][S04] |
| S05 | [Bahdanau et al. — Neural Machine Translation by Jointly Learning to Align and Translate（2014）][S05] |
| S06 | [Google DeepMind — Gemini 4 Neon model card（11/18）][S06] |
| S07 | [Google Cloud — What's new with the Gemini agent（12/9）][S07] |
| S08 | [9社共同声明 — Joint statement on transition to post-quantum cryptography（12/2付）][S08] |
| S09 | [Anthropic / OpenAI — Recent advances in cryptography（12/5）][S09] |
| S10 | [Australian Cyber Security Centre — AI and the future of cryptography（12/2）][S10] |
| S11 | [OpenAI — Daybreak Trusted Access][S11] |
| S12 | [OpenAI — Daybreak Trusted Access requirements][S12] |
| S13 | [OpenAI — Scaling a coordinated response to critical vulnerabilities（12/8）][S13] |
| S14 | [OpenAI API — Models][S14] |
| S15 | [OpenAI — Introducing GPT-6.2 Astra and Sol（11/17）][S15] |
| S16 | [Anthropic — Claude Fable 5.2][S16] |
| S17 | [Anthropic — Introducing Claude Sonnet 5.5][S17] |
| S18 | [Anthropic — Introducing Claude Haiku 5.5][S18] |
| S19 | [Google — Introducing Gemini 4 Neon（11/18）][S19] |
| S20 | [Peter Yang — Neon / Opus 5.5 / Carbon実測・著者公開の動画文字起こし（11/19）][S20] |
| S21 | [Every — GPT-6.2 Astra and Solの初期評価（11/17、公開部分）][S21] |
| S22 | [Reddit r/codex — How do you use GPT's 6.2?（利用者の原投稿と返信）][S22] |

[S01]: https://www.claymath.org/news/millennium-prize-problems-update/
[S02]: https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/
[S03]: https://www.claymath.org/millennium/riemann-hypothesis/
[S04]: https://research.google/pubs/attention-is-all-you-need/
[S05]: https://arxiv.org/abs/1409.0473
[S06]: https://deepmind.google/models/model-cards/gemini-4-neon/
[S07]: https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent
[S08]: https://openai.com/index/joint-statement-post-quantum-cryptography/
[S09]: https://www.anthropic.com/news/joint-statement-cryptography
[S10]: https://www.cyber.gov.au/blog/ai-and-the-future-of-cryptography
[S11]: https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access
[S12]: https://help.openai.com/en/articles/20001734-openai-daybreak-trusted-access-requirements
[S13]: https://openai.com/index/vulnerability-response-with-ai/
[S14]: https://developers.openai.com/api/docs/models
[S15]: https://openai.com/index/introducing-gpt-6-2-astra-sol/
[S16]: https://www.anthropic.com/claude/fable
[S17]: https://www.anthropic.com/claude-sonnet-5-5
[S18]: https://www.anthropic.com/claude-haiku-5-5
[S19]: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
[S20]: https://github.com/petergyang/behind-the-craft-transcripts/blob/main/transcripts/2026/196-i-tested-gemini-4-neon-vs-claude-opus-5-5-full-breakdown.md
[S21]: https://every.to/vibe-check/vibe-check-gpt-6-2-astra-and-sol-leave-us-wanting-more
[S22]: https://www.reddit.com/r/codex/comments/1y0hfua/how_do_you_use_gpts_62/
