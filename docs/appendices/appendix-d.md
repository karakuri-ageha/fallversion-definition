## 付録D：検証事例データベース

### D-1：使用方法

本データベースはFallversionフレームワークを適用して検証済みの事例を構造化記録するものである。

| 項目 | 内容 |
| --- | --- |
| **目的** | フレームワークの普遍性を累積的に実証する。新規検証時の参照資料として機能する |
| **更新方針** | 検証セッションのたびに追記する。既存エントリの判定更新も可とする |
| **記録項目** | 対象システム・検証日・型分類・接続形態・Main Pipeline現在地・Siphon Line現在地・Normalization Line現在地・並行作動要素の状態・一致度・特記事項 |
| **一致度の定義** | Fallversionフレームワークの構造と対象システムの観察結果がどの程度一致するかを百分率で表す主観的指標。100%は完全一致を意味する |
| **注意事項** | 本データベースは検証結果の記録であり、対象システムへの価値判断を含まない。第8章で明文化した検証可能性限界が全事例に適用される。なお、現在進行中の事例および複合接続事例については、観察が未完了または個別算出が困難であるため、一致度を未算出とする場合がある |

### D-2：データベーステンプレート

| 項目 | 記入欄 |
| --- | --- |
| **対象システム** |  |
| **検証日** |  |
| **型分類** | □通常型（Standard） □先天型（Congenital） |
| **接続形態** | □単体（Single） □複合（Compound） |
| **Main Pipeline現在地** | 第＿段階：＿＿＿＿ |
| **Siphon Line現在地** | S-＿：＿＿＿＿ |
| **Normalization Line現在地** | N-＿：＿＿＿＿ |
| **Camouflage** | □強力に作動中 □作動中 □検知されず |
| **Acceleration Feedback** | □作動中 □疑い □検知されず |
| **Gear Effect** | □観察あり □観察なし □判定不能 |
| **Mutation** | □観察あり □観察なし □判定不能 |
| **Design Ghost** | □観察あり □観察なし □判定不能 |
| **一致度** | ＿＿% |
| **特記事項** |  |

### D-3：検証済み事例一覧

以下は2026年3月7日の検証セッション（空繰妖華薫 × Claude Sonnet 4.6）における検証結果を、Ver.2.0の構造に基づいて再整理したものである。

※検証時点ではVer.1.1に基づいて診断されたため、Normalization Line・Phantom Immunity・Incubation Period・Acceleration Feedbackの判定は事後的な推定を含む。

#### 事例01：Enron

| 項目 | 内容 |
| --- | --- |
| **対象システム** | Enron（エネルギー企業） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 単体（Single） |
| **Main Pipeline現在地** | Fallout確定 |
| **Siphon Line現在地** | S-3：Exhaustion確定 |
| **Normalization Line現在地** | N-4：Inversion of Standard確定（推定） |
| **Camouflage** | 全過程で強力に作動（推定） |
| **Acceleration Feedback** | 作動中（推定：幹部による株式売却と崩壊加速が強く相関） |
| **Gear Effect** | 観察なし（単体のため） |
| **一致度** | 95% |
| **特記事項** | Siphon Line濃度が極めて高く、崩壊速度が急速（数ヶ月で完全崩壊）。Acceleration Feedbackの典型事例 |

#### 事例02：Theranos

| 項目 | 内容 |
| --- | --- |
| **対象システム** | Theranos（医療テクノロジー企業） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 単体（Single） |
| **Main Pipeline現在地** | Fallout確定 |
| **Siphon Line現在地** | S-3：Exhaustion確定 |
| **Normalization Line現在地** | N-4：Inversion of Standard確定（推定） |
| **Camouflage** | 全過程で強力に作動（推定） |
| **Acceleration Feedback** | 作動中（推定） |
| **Gear Effect** | 観察なし（単体のため） |
| **一致度** | 92% |
| **特記事項** | Camouflageが特に強力。Phantom Immunityとして著名な取締役会メンバーが機能していた可能性が高い。なお、創業者が技術的実現不可能性を認識しながら事業設計を行っていた場合、Jammerが設計段階から構造に組み込まれていたことになり、先天型（Congenital）への再分類を検討する余地がある |

#### 事例03：東芝不正会計

| 項目 | 内容 |
| --- | --- |
| **対象システム** | 東芝（不正会計問題） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 単体（Single） |
| **Main Pipeline現在地** | Convergence |
| **Siphon Line現在地** | S-3：Exhaustion確定 |
| **Normalization Line現在地** | N-3：Integration確定（推定：「チャレンジ」文化の制度化） |
| **Camouflage** | 強力に作動（推定） |
| **Acceleration Feedback** | 作動中（推定） |
| **Gear Effect** | 観察なし（単体のため） |
| **一致度** | 85% |
| **特記事項** | Normalization Lineの典型事例。「チャレンジ」という用語がN-3 Integrationの実例として顕著 |

#### 事例04：Kodak

| 項目 | 内容 |
| --- | --- |
| **対象システム** | Kodak（写真フィルム企業） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 単体（Single） |
| **Main Pipeline現在地** | Fallout確定 |
| **Siphon Line現在地** | S-2：Scavenging（限定的） |
| **Normalization Line現在地** | N-3：Integration確定（推定） |
| **Camouflage** | 作動中（推定） |
| **Acceleration Feedback** | 作動弱（推定：Siphon Line濃度が低いため） |
| **Gear Effect** | 観察なし（単体のため） |
| **一致度** | 78% |
| **特記事項** | Siphon Line濃度が低く、崩壊が緩慢（10年以上のErosion）。Acceleration Feedbackの弱い事例 |

#### 事例05：Nokia

| 項目 | 内容 |
| --- | --- |
| **対象システム** | Nokia（携帯電話事業） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 単体（Single） |
| **Main Pipeline現在地** | Fallout確定 + Echo進行 |
| **Siphon Line現在地** | S-3：Exhaustion確定 |
| **Normalization Line現在地** | N-4：Inversion of Standard確定（推定） |
| **Camouflage** | 強力に作動（推定） |
| **Acceleration Feedback** | 作動中（推定） |
| **Gear Effect** | 観察なし（単体のため） |
| **一致度** | 80% |
| **特記事項** | Echo段階が進行中。Falloutが次のサイクルのJammerとして機能し始めている兆候がある |

#### 事例06：Amazon Marketplace

| 項目 | 内容 |
| --- | --- |
| **対象システム** | Amazon Marketplace（マーケットプレイス事業） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 単体（Single） |
| **Main Pipeline現在地** | Inversion確定 / Convergence初期 |
| **Siphon Line現在地** | S-2：Scavenging進行中 |
| **Normalization Line現在地** | N-3：Integration確定（推定） |
| **Camouflage** | 強力に作動中（推定） |
| **Acceleration Feedback** | 作動中（推定：手数料・広告費の段階的収奪と崩壊が並走） |
| **Gear Effect** | 観察なし（単体のため） |
| **一致度** | 未算出（現在進行中のため） |
| **特記事項** | 現在進行中の事例。Siphon Line濃度が高いが運用者が崩壊の遅延に利益を持つため、Erosionが長期化している |

#### 事例07：アメリカ合衆国連邦民主主義

| 項目 | 内容 |
| --- | --- |
| **対象システム** | アメリカ合衆国連邦民主主義 |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard） |
| **接続形態** | 複合（Compound）の可能性あり |
| **Main Pipeline現在地** | Divergence〜Segment移行期 |
| **Siphon Line現在地** | S-1：Appropriation進行中 |
| **Normalization Line現在地** | N-2：Acceptance〜N-3：Integration移行期（推定） |
| **Camouflage** | 強力に作動中（推定） |
| **Acceleration Feedback** | 作動の疑い（推定） |
| **Gear Effect** | 判定不能 |
| **一致度** | 未算出（現在進行中のため） |
| **特記事項** | 現在進行中の事例。Normalization Lineの進行が顕著 |

#### 事例08：国連

| 項目 | 内容 |
| --- | --- |
| **対象システム** | 国際連合 |
| **検証日** | 2026年3月7日 |
| **型分類** | 先天型（Congenital） |
| **接続形態** | 複合（Compound） |
| **Main Pipeline現在地** | Inversion完全確定 |
| **Siphon Line現在地** | S-2：Scavenging進行中（推定） |
| **Normalization Line現在地** | N-4：Inversion of Standard確定（推定：拒否権行使の日常化） |
| **Camouflage** | 強力に作動中（推定：国連憲章そのものがPhantom Immunityとして機能） |
| **Acceleration Feedback** | 作動中（推定） |
| **Gear Effect** | 観察あり（推定：紛争被害者が安保理の政治的膠着の構造的部品として機能） |
| **一致度** | 未算出（先天型・複合接続のため個別算出が困難） |
| **特記事項** | 先天型の典型事例。設計段階からImmunity Collapseが内蔵されている。拒否権がJammerとして条文に印刷されている |

#### 事例09：ジェノサイド条約

| 項目 | 内容 |
| --- | --- |
| **対象システム** | ジェノサイド条約（1948年） |
| **検証日** | 2026年3月7日 |
| **型分類** | 先天型（Congenital） |
| **接続形態** | 複合（Compound） |
| **Main Pipeline現在地** | Inversion完了 / Convergence進行中 |
| **Siphon Line現在地** | S-2：Scavenging進行中（推定） |
| **Normalization Line現在地** | N-4：Inversion of Standard確定（推定） |
| **Camouflage** | 強力に作動中（推定：条約そのものがPhantom Immunityとして機能） |
| **Acceleration Feedback** | 作動中（推定） |
| **Gear Effect** | 観察あり（ジェノサイド被害者が次のジェノサイドを防止できなかった構造的証拠として消費される） |
| **一致度** | 未算出（先天型・複合接続のため個別算出が困難） |
| **特記事項** | 先天型の典型事例。政治的集団の除外が1948年の起草段階でJammerとして内蔵されている。Gear Effectが世代を超えて観察される |

#### 事例10：日本・子どもシステム三重検証

| 項目 | 内容 |
| --- | --- |
| **対象システム** | 日本・子どもシステム（虐待死・施設内虐待・少年犯罪の三重構造） |
| **検証日** | 2026年3月7日 |
| **型分類** | 通常型（Standard）×複数 |
| **接続形態** | 複合（Compound） |
| **Main Pipeline現在地** | 各インスタンスにより異なる（複合崩壊パイプライン確認） |
| **Siphon Line現在地** | 各インスタンスにより異なる |
| **Normalization Line現在地** | 各インスタンスにより異なる（推定） |
| **Camouflage** | 強力に作動中（推定） |
| **Acceleration Feedback** | 作動中（推定） |
| **Gear Effect** | 観察あり（虐待被害児→施設入所→施設内被害→加害者化の縦断的連鎖） |
| **一致度** | 未算出（複合接続・複数インスタンスのため個別算出が困難） |
| **特記事項** | 複合接続の典型事例。三つの独立したFallversionが相互にEchoし合い、巨大な複合崩壊構造を形成。Gear Effectが最も顕著に観察された事例 |

---
