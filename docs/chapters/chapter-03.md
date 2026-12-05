## 第3章：内部構造

Fallversionは三つの内部構造モジュールを持つ。各モジュールは独立した主語と進行過程を持ちながら、トリガーと合流によって有機的に接続される。

| 内部構造 | 主語 | 機能 | 要素数 |
| --- | --- | --- | --- |
| Main Pipeline | システム | 崩壊過程の記述 | 10段階＋第0段階下位構造1要素（Phantom Immunity）＋Fallout内部構造1要素（Design Ghost） |
| Siphon Line | 運用者 | 収奪過程の記述 | 3要素 |
| Normalization Line | システム参加者全体 | 認識の正常化過程の記述 | 4要素 |

### 第1節：Main Pipeline

Main Pipelineはシステム自体の崩壊過程を記述する。各要素は順序的に作動し、不可逆的に進行する。Ver.2.0ではVer.1.1の10要素に、Incubation Period（潜伏期間）およびPhantom Immunity（幻影免疫）を追加し、Design Ghost（設計亡霊）をFalloutの内部構造として新設した。

| 要素名 | 読み | 語源 | 定義 | 段階上の役割 |
| --- | --- | --- | --- | --- |
| **Immunity Collapse** | イミュニティ・コラプス | 免疫崩壊 | システムが本来内蔵していた自己修復機能が、運用者によって無効化される現象 | 第0段階：防壁消失 |
| **Phantom Immunity** | ファントム・イミュニティ | 幻影免疫 | Immunity Collapseの完了後、自己修復機能の外殻のみが残存し、免疫が「存在するかのように見える」状態。形骸化した監査機関・名目上の内部通報制度等、機能を失った免疫の残骸がCamouflageの素材として二次利用される | 第0段階下位構造：免疫の残骸 |
| **Incubation Period** | インキュベーション・ピリオド | 潜伏期間 | Immunity Collapseが完了してからJammerが発火するまでの間に、システムが表面上は健全に機能している期間。免疫は既に無いが、設計の慣性によってシステムが動き続けている | 第0.5段階：潜伏 |
| **Jammer** | ジャマー | 妨害電波 | 運用者が設計意図に逆行する起点行為。Fallversionの発火点 | 第1段階：点火 |
| **Pandemic** | パンデミック | 汎発・全域感染 | Jammerによる逸脱がシステム内部に伝染的に拡大する過程 | 第2段階：感染拡大 |
| **Erosion** | エロージョン | 浸食・風化 | 急激な破壊ではなく、設計意図が漸次的に風化する緩慢な崩壊過程。検知されないまま進行する | 第2.5段階：緩慢浸食 |
| **Divergence** | ダイバージェンス | 発散・分岐 | 感染と浸食の結果、システムが本来の設計から多方向に分裂・乖離する現象 | 第3段階：分裂 |
| **Segment** | セグメント | 区分・断片 | 分裂した各断片が孤立し、断片間の相互接続が失われる現象。Siphon Line S-3 Exhaustionの合流により確定する | 第4段階：孤立化 |
| **Inversion** | インバージョン | 反転 | 設計意図と正反対の結果が発現する現象。手段と目的が逆転し、本来の目的が完全に失われる | 第5段階：反転 |
| **Convergence** | コンバージェンス | 収束・集約 | 分裂した各変異体が、同一の崩壊パターンに収束する現象 | 第6段階：崩壊収束 |
| **Fallout** | フォールアウト | 放射性降下物 | システム消滅後も崩壊の影響が長期にわたり残留する汚染効果。内部にEchoとDesign Ghostという相反する二つの残留物を含む | 残留段階：長期汚染 |
| **Echo** | エコー | 反響・残響 | Falloutが新たなFallversionのJammerとして機能し、崩壊サイクルが再起動する現象。自己参照型（自己のFallout→自己のJammer）と相互参照型（他のインスタンスのFallout→自己のJammer、およびその逆）の二つの動作形態を持つ | 再起動段階：循環 |

#### Falloutの内部構造

Falloutは単一の残留物ではなく、その内部に相反する二つの残留物を含む。

| 残留物 | 定義 | 作用方向 | 結果 |
| --- | --- | --- | --- |
| **Echo** | 崩壊パターンの残留。次のサイクルのJammerとして機能する | 崩壊の伝播 | 同一の崩壊構造が再起動する |
| **Design Ghost（設計亡霊）** | 元の設計意図の断片がFallout内に「亡霊」として残留する現象。次のサイクルにおいて「かつての理想」への郷愁としてシステム再建の動機となるが、その再建が構造的に先天型Fallversionを再生産する | 設計意図の幻影の伝播 | 「理想の復元」を掲げた再建が、設計段階からJammerを内蔵した新システムを生成する |

| 項目 | Echo | Design Ghost |
| --- | --- | --- |
| 残留するもの | 崩壊パターン | 設計意図の断片 |
| 次サイクルへの影響 | Jammerとして崩壊を再起動 | 再建動機として先天型Fallversionを生成 |
| 方向性 | 破壊の継承 | 理想の幻影の継承 |
| 関係 | 同一Fallout内に共存し、相反する方向から次のサイクルを駆動する |  |

#### Phantom Immunityの構造的位置

Phantom ImmunityはImmunity Collapseの下位構造として位置づけられる。独立した段階ではなく、Immunity Collapseが完了した時点で自動的に発生する残存物である。

| 項目 | Immunity Collapse | Phantom Immunity |
| --- | --- | --- |
| 性質 | 免疫機能の無効化 | 無効化された免疫の外殻の残存 |
| 順序 | 先行 | Immunity Collapseの完了と同時に発生 |
| 段階表記 | 第0段階 | 第0段階下位構造 |
| Camouflageとの関係 | Camouflageの対象になる | Camouflageの最も強力な素材となる |
| 危険性 | 免疫が失われる | 免疫が存在するかのような錯覚を維持し、Incubation Periodを長期化させる |

#### 先天型（Congenital）における段階の省略

先天型FallversionではMain Pipelineの初期段階が設計時に内蔵されている。

| 段階 | 通常型（Standard） | 先天型（Congenital） |
| --- | --- | --- |
| 第0段階：Immunity Collapse | 運用中に発生 | 設計段階で確定済み。自己修復機能が設計に含まれていない |
| 第0段階下位構造：Phantom Immunity | Immunity Collapse後に残存 | 設計文書・憲章・条文そのものがPhantom Immunityとして機能する |
| 第0.5段階：Incubation Period | 免疫喪失後の潜伏 | 設立直後から潜伏状態に入る。設計の慣性ではなく、設立直後の関係者や世論が抱く期待（新設の期待）が潜伏を維持する |
| 第1段階：Jammer | 運用中に発火 | 設計段階で条文・制度として印刷済み |
| 第2段階以降 | 順序的に進行 | 通常型と同一の進行を辿る |

### 第2節：Siphon Line

Siphon Lineはシステムの崩壊に乗じて、運用者が価値を吸い上げる収奪過程を記述する。Main Pipelineの特定段階をトリガーとして起動し、最終的にMain Pipelineへ合流する。Ver.1.1から構造変更はない。

| 要素名 | 読み | 語源 | 定義 | Siphon内の役割 |
| --- | --- | --- | --- | --- |
| **Appropriation** | アプロプリエーション | 私物化 | 風化したシステムから、運用者が全体設計を無視して都合の良い部分を恣意的に切り取る行為 | S-1：私物化 |
| **Scavenging** | スカベンジング | 残骸漁り | 分裂した断片から、残存する価値をさらに収奪する行為 | S-2：残骸漁り |
| **Exhaustion** | エグゾースチョン | 枯渇 | 二度の収奪により、断片の残存価値が完全に消失する状態 | S-3：枯渇 |

| Siphon Line動作仕様 | 内容 |
| --- | --- |
| **起動トリガー** | Main PipelineのErosionにより全体像が不可視になった時点 |
| **S-1 → S-2 移行条件** | Main PipelineのDivergenceによりシステムが分裂した時点 |
| **合流点** | S-3 ExhaustionがMain PipelineのSegmentを確定させる |
| **主語** | システムではなく運用者 |
| **本質** | 崩壊からの利益抽出 |

### 第3節：Normalization Line

Normalization Lineは、Erosionによって風化した逸脱が「新しい正常」として制度・文化・言語に定着する過程を記述する。Siphon Lineが「価値の収奪」を記述するのに対し、Normalization Lineは「認識の収奪」を記述する。逸脱が収奪されるのではなく、正常の定義そのものが書き換えられる。

| 要素名 | 読み | 語源 | 定義 | Normalization内の役割 |
| --- | --- | --- | --- | --- |
| **Tolerance** | トレランス | 許容 | 逸脱への違和感が薄れ始める段階。「おかしい」という感覚が「まあ仕方ない」へと移行する | N-1：許容 |
| **Acceptance** | アクセプタンス | 受容 | 逸脱が「仕方ない」として処理される段階。異常が日常の一部として受け入れられる | N-2：受容 |
| **Integration** | インテグレーション | 統合 | 逸脱が制度・言語・文化に組み込まれる段階。逸脱を前提とした運用規則・慣習・用語が形成される | N-3：統合 |
| **Inversion of Standard** | インバージョン・オブ・スタンダード | 基準反転 | 元の設計意図を「古い」「非現実的」として否定する認識が定着する段階。逸脱が新基準となり、原設計への回帰が「逸脱」として扱われる | N-4：基準反転 |

| Normalization Line動作仕様 | 内容 |
| --- | --- |
| **起動トリガー** | Main PipelineのErosionが一定期間継続した時点 |
| **N-4の影響** | Main PipelineのInversionを加速する。制度レベルの基準反転が、Inversionの確定を不可逆にする |
| **主語** | 運用者に限定されない。システム参加者全体（運用者・利用者・観察者を含む） |
| **本質** | 認識の収奪。正常の定義の書き換え |
| **Camouflageとの差異** | Normalization LineがN-4 Inversion of Standardに到達した環境では、Camouflageは不要になる。逸脱が正常そのものになっているからである |
| **Siphon Lineとの差異** | Siphon Lineは「価値」を収奪する。Normalization Lineは「認識」を収奪する。対象が異なるが、両者は同時並行で進行し相互に強化し合う |

### 第4節：三構造の相互接続

三つの内部構造は独立して進行するのではなく、以下の接続点によって有機的に連動する。

| 接続種別 | 起点 | 終点 | 接続の性質 |
| --- | --- | --- | --- |
| **トリガー** | Main Pipeline: Erosion | Siphon Line: S-1 Appropriation | Erosionにより全体像が不可視になった時点でSiphon Lineが起動する |
| **トリガー** | Main Pipeline: Divergence | Siphon Line: S-2 Scavenging | Divergenceによる分裂がScavengingの機会を生む |
| **トリガー** | Main Pipeline: Erosion（継続） | Normalization Line: N-1 Tolerance | Erosionの継続が認識の正常化を起動する |
| **合流** | Siphon Line: S-3 Exhaustion | Main Pipeline: Segment | Exhaustionが Segmentを確定させる |
| **加速** | Normalization Line: N-4 Inversion of Standard | Main Pipeline: Inversion | 基準反転がInversionの確定を不可逆にする |
| **相互強化** | Siphon Line全体 | Normalization Line全体 | 価値の収奪が認識の正常化を促進し、認識の正常化が収奪への抵抗を消滅させる |

※上記テーブルは三構造間の直接的な接続点を記述する。並行作動要素（Camouflage・Acceleration Feedback）による間接的な横断的作用については第4章を参照。

---
