# 横断的データ利用条項ドラフト — 法務・実装レビュー

- レビュー日：2026-11-23
- 対象：`aggregated-data-clause-draft.md`（2026-11-23、全8章）
- 判定：**現状のまま本番実装・既存顧客への一括適用は推奨しない**
- 評価範囲：提出ドラフト本文および公開法令・当局ガイダンス。**TSX原本、DPA、実際のデータ構造、契約締結過程、各国の現地実務は未確認**。ドラフト記載のファイル行番号や「本番配信中」は独立検証していない。
- 優先度：P0＝公開前に必須、P1＝公開前に強く推奨、P2＝品質・運用改善。

## 1. エグゼクティブサマリー

「自社POS/業務サービス由来の非個人・非識別的な集計データを用いて、匿名ベンチマークを提供する」という基本構想自体は合理的。ただし本ドラフトには、(1)元データの個人データ該当性、(2)匿名化処理の法的根拠と処理者の指示、(3)5社閾値を匿名性の十分条件とみなす傾向、(4)営業秘密と競争上機微な情報、(5)広範な永久利用・財産権宣言、(6)与信と第三者提供の区分、(7)契約変更の適用、の重要な未解決問題がある。

**推奨方針**：最初のリリースは、法人顧客のPOSから得られる適法に利用可能な非個人の売上・商品カテゴリ情報に限定。分析結果の公開は5社条件に加えて優越寄与、再識別、時系列差分、競争法の審査を必須化。BOM・原価・レシピ、スタッフ使用状況、信用評価、第三者への顧客別開示は別モジュール・別契約にする。

## 2. 指摘一覧

| ID | 優先 | 原文の場所 | 問題点 | 推奨アクション |
|---|---|---|---|---|
| R01 | **P0** | §2 A, L58–66 | 「法人の売上データはそれ自体が個人データでない」から「GDPR規律を構造的に回避」と断定。個人事業主、従業員別の販売、特定個人を示す少数取引、決済・予約・ロイヤルティとの結合で個人データになり得る。 | 収集フィールド単位で分類。自然人を識別可能な情報・外部ID・自由記述・少数取引を排除し、法人データにも秘密保持を適用。 |
| R02 | **P0** | §1 G3, §2 A, §4 | 受託処理した個人データを匿名化する**工程**は、それ自体GDPRの処理。完成品が匿名でも、処理者が新規自社目的で入力データを処理できるとは限らない。 | 役割・目的ごとのcontroller/processorマトリクス、DPAと処理指示、必要に応じた別管理者目的・法的根拠・通知を確認。 |
| R03 | **P0** | §2 C, §3.2, §4.2 | `k ≥ 5`を匿名化保証に近い形で使用。5社でも1社の支配的寄与、地域/商品/時間の細分化、差分攻撃で企業を推測可能。自然人匿名化にも十分条件ではない。 | 5**独立事業者**に加え、寄与集中の定量検査、セル最少件数、粒度制限、クエリ差分・反復取得対策、再識別リスク評価を実装。 |
| R04 | **P0** | §3.2, L108 | データ種別にBOM、レシピ、原価、在庫・価格弾力性を含み、営業秘密や極めて機微な競争情報を過度に広くライセンス化する。 | MVPの対象から原価・レシピ/BOM・仕入条件を除外。必要なら個別オプトイン、秘密保持、利用目的・保持期間・アクセス制限を追加。 |
| R05 | **P0** | §3.2 L112–114, §3.3 | 競合への直近の価格・数量・需要情報や、価格推奨が競争法上の情報交換・協調を促す可能性。5社基準だけでは解消しない。 | 価格・コスト・供給の機微情報は歴史化/広域化し、競争先間の現行・将来の情報交換につながる詳細分析を禁止。価格推奨エンジンは競争法レビュー後。 |
| R06 | **P0** | §3.1 L96; §3.2 L114 | 「Aggregated Data is and remains our property」「termination後も存続」がデータの所有権を一括宣言し、知財・営業秘密・第三者データに過剰に波及する。 | 原データの顧客権利は維持。「法令・契約に従って適法に作成された集計結果を利用する限定的権利」に変更。終了後の処理と保持を明示。 |
| R07 | **P0** | §3.3 L126–128 | 事業者ごとの与信分析と金融機関への**生データ提供**を包括Termsに組み込む。誰が管理者か、金融機関への提供項目、AML/KYC、信用情報、プロファイリング、人への影響が未整理。 | 与信サービスは別契約・明確な申込アクション・データ提供明細・受領者と役割の開示を条件とし、個人データがあればGDPR Art. 13/14/22等を個別評価。 |
| R08 | **P0** | §4.2 L154–156 | 「匿名化後はGDPRの権利が適用されない」は真に匿名な**成果物**についてのみ正しい。元データ・匿名化過程まで権利が消えるように読める。`legitimate interest`を一律に断言しつつ純粋な法人データにはGDPRの法的根拠は不要。 | 元データと匿名化済み成果物を区別し、個人データを扱う工程での法的根拠・通知・権利を説明。正当利益を使う場合はLIAを実施。 |
| R09 | **P0** | §2 B L70–75; §3.3 L128 | 「オプトアウト不可」は契約上の参加条件としても、個人データについてのGDPR異議申立権等を否定できない。 | 非個人データの契約条件として位置付け、`Nothing ... limits mandatory data-protection rights`を明記。予期せぬ二次利用は分離可能な参加選択を検討。 |
| R10 | **P0** | §5 L173–188 | 30日通知のみで新たな無期限・商業目的利用を既存顧客へ当然に適用できるとは限らない。契約変更条項、顧客への不利益、異議・解約の権利、黙示同意の有効性を要確認。 | 既存契約の変更権限と同意方式を法務確認。重大な用途拡張には積極的承諾/更新契約も選択。効力発生日まで新目的処理しない。 |
| R11 | **P1** | §3.1 L96 | ライセンス対象の `such data` が曖昧。POS内の決済・顧客個人・従業員・加盟店秘匿情報が混在し得る。 | Business Data定義、Excluded Data定義、Permitted Purposesを別立て。DPA優先条項と衝突時の優先順位を明示。 |
| R12 | **P1** | §3.2 L108–114 | `Aggregated Data`を「匿名化」「集計」「非識別」を混在使用。企業非識別性と自然人匿名化を同一の表現で扱う。 | `De-identified Business Benchmark Output`など定義を分け、個人情報の法的匿名化と店舗営業秘密の非開示を別評価。 |
| R13 | **P1** | §4.1–4.3 | Privacy Policyに追加する用途と実際に取得する個人データの項目、受領者、保存期間、反対権、目的間の兼用が対応していない。 | 個人データが関与する場合だけArt. 13/14の開示を追加。処理活動記録・DPA・サブプロセッサー通知とも整合。 |
| R14 | **P1** | §4.3 L160–165 | `we only share it when necessary to operate or improve`が、別項の第三者金融機関提供・信用評価と内部矛盾する可能性。 | 個人データの第三者共有が実際に生じるなら限定目的・受領者・法的根拠をPrivacy Policyで整合的に改訂。匿名結果の商用提供と分離。 |
| R15 | **P1** | §3.3 L128 | 「identifiable analyticsへのprior written consent」と「与信パートナーへの提供例外」が混在。法人の契約上の同意とGDPR上の本人同意は別概念。 | `merchant's express contractual authorization`と`data subject consent (where legally required)`を区別。 |
| R16 | **P1** | §3.2 L112 | 5 `separate businesses` の数え方が未定義。同一オーナーが5法人/5店舗を保有する場合や加盟店グループの場合に実質1社が特定され得る。 | 共通支配下を1独立グループとして数え、最小独立グループ数・少数支配比率をポリシーに定義。 |
| R17 | **P1** | §3.2 | 集計統計の複数クエリの差分・時刻変化・フィルタで秘密が暴露される危険。 | 最少粒度、抑制ルール、丸め、履歴遅延、クエリ予算、複数リリース間の差分テストを実装。 |
| R18 | **P1** | §3.2–3.3 | 分析モデルの「学習」目的、重み・推定値・顧客別出力、再現・記憶リスクが契約上不明。 | モデル学習とベンチマーク公表の権利を分離。非個人データ限定、モデル抽出・機密推定リスク、第三者モデルへの送信、消去条件を明文化。 |
| R19 | **P1** | §5 | 過去データ利用の問題をGDPR目的外利用に偏って整理。非個人データでも当時の秘密保持契約・契約上の利用範囲が問題。 | 利用開始日と履歴窓を設定し、過去データは個別の権利・契約レビュー後にのみ算入。 |
| R20 | **P1** | §6/7 | TSXのみを正典とする実装判断は、実際のサービス契約、注文書、DPA、API/アプリ固有規約、契約交渉メールを十分に考慮していない。 | 契約文書の優先順位、バージョン管理、顧客ごとの同意記録を確認。旧文書は即削除より保全・アーカイブ。 |
| R21 | **P1** | §8 | EU Data Actの不公正契約条項リスクが未検討。B2Bデータ利用条項の一方的拡張は取引上の利益を不当に損なう場合に問題となり得る。ただし適用範囲は個別検討が必要。 | Data Act Art. 13該当性の分析。極端な片務的・無期限ライセンスは避け、利用制限・顧客保護を明示。 |
| R22 | **P1** | §4.2 | 利益衡量、必要性、目的限定、データ最小化を判断せずにArt. 6(1)(f)の成立を断定。 | 個人データの目的ごとにLIA、必要ならDPIAを実施し、実態と一致する根拠だけ記載。 |
| R23 | **P2** | §5 L181–184 | 例示日付「2026-12-15」から「2027-01-14」への移行は、適用の始点・終点が顧客に分かりにくい。30日が暦日か営業日かも明記なし。 | 顧客ごとの通知日、効力発生日（タイムゾーン）、旧版適用終了日時と受諾の証跡を定義。 |
| R24 | **P2** | §7 L223–229 | 英語のみの約款を「B2Bなので一般に許容」「翻訳不要」と簡略化。実際の対象法域、約款組入れ、言語の理解可能性を確認する必要がある。 | 対象国の弁護士に確認。少なくとも通知・重要変更要約・サポートFAQは顧客向け言語で提供。 |

## 3. 最重要の修正文案（英語、原ドラフトの全面差替えではなく安全側の基礎案）

> **注意**：以下は法務審査のためのサンプルであり、元データが本当に非個人データである場合のみ想定する。DPA、サービスごとの権限、技術実装を検証するまで本番使用不可。

### 3.1 Definitions / Scope（R01, R02, R11, R12）

```text
"Eligible Business Data" means business-operational data generated in connection with a customer's use of the Services that Sciometa is contractually permitted to use for the purposes expressly described in this section. Eligible Business Data excludes personal data, payment card data, directly identifiable customer or employee records, free-text fields containing personal data, and information designated as confidential trade secrets under an applicable agreement, unless expressly agreed otherwise in writing.

Before processing any data to generate benchmark outputs, we will determine whether the source data or the processing operation involves personal data. If it does, such processing will be governed by the applicable data protection terms, instructions, legal basis, and transparency requirements. This section does not authorize the processing of personal data beyond those requirements.
```

### 3.2 Aggregated Benchmark Outputs（R03–R06, R16–R18）

```text
Subject to the limitations in this section, we may use Eligible Business Data to produce statistical benchmark outputs that do not disclose or reasonably permit the inference of the identity or confidential business information of any contributing customer ("Benchmark Outputs").

We will apply disclosure-control measures appropriate to the sensitivity, market context and granularity of each output. Such measures will include a minimum of five independently controlled contributing business groups, limits on disproportionate contributions, suppression of small cells, and controls against inference through repeated queries or comparisons across reports. Meeting the minimum group threshold alone does not establish anonymity or permit disclosure.

We will not disclose customer-specific sales, prices, costs, supplier terms, recipes, bills of materials, or other competitively sensitive information to another customer. We will not provide outputs intended to coordinate prices or other competitive conduct.

Customers retain their rights in their underlying data. Subject to applicable law, confidentiality obligations and the rights of third parties, Sciometa may use lawfully generated Benchmark Outputs for its analytics and benchmarking services. This does not grant Sciometa ownership of the customer's underlying data or waive any mandatory rights.
```

### 3.3 No impairment of data protection rights（R08–R09）

```text
Nothing in these Terms excludes or restricts any rights or protections that apply to personal data under applicable data protection law. Any anonymisation process involving personal data remains subject to applicable law until the resulting data can properly be considered anonymous.
```

### 3.4 Credit and risk analysis — separate authorization（R07, R15）

```text
Customer-specific credit or financing assessments, and disclosures of customer-specific data to financing partners, will be governed by a separate application, order form or financing agreement specifying the purposes, categories of data, recipients, roles, applicable legal bases and retention arrangements. We will not initiate such assessments or disclosures solely on the basis of the general benchmarking permission in these Terms.
```

### 3.5 Existing customers（R10, R19）

```text
Material expansions of permitted data uses will take effect for an existing customer only in accordance with the applicable contract amendment provisions and mandatory law. We will provide appropriate advance notice and, where required, obtain express acceptance. Data collected before the effective date will not be used for a newly introduced purpose unless the applicable contractual and legal requirements have been verified.
```

## 4. 推奨設計：用途とデータの境界

| 用途 | 推奨する初期運用 | 契約/法務要件 |
|---|---|---|
| 法人顧客の月次カテゴリ別売上ベンチマーク | 条件付き可 | 非個人データの適法な利用権、独立5事業者＋推測抑制、競争法評価 |
| 商品価格・時間帯別需要のリアルタイム競合比較 | 初期段階では避ける | 競争法・推測可能性の詳細評価 |
| 原価、仕入先、BOM、レシピ | デフォルト除外 | 明示的な個別契約、営業秘密保護 |
| スタッフ別稼働・個人別販売実績 | デフォルト除外 | GDPR役割、法的根拠、労働関係データ保護 |
| 顧客識別可能な注文、予約、ロイヤルティ | デフォルト除外 | DPA・管理者の指示、匿名化前工程の適法性 |
| 顧客別与信、銀行等への顧客別データ共有 | 別申込でのみ | 分離した契約・明示的権限・受領者・役割・法的根拠 |
| ベンチマークモデル学習 | 別途仕様確定後 | 入力限定、モデルの秘密推定リスク、保持・再利用条件 |

## 5. 実装・公開前のゲートチェック

- [ ] 顧客種別（法人/個人事業主）と各データ項目の個人データ判定
- [ ] Controller / Processor / Joint Controller の役割マップとDPA整合
- [ ] 契約上のデータ利用権、秘密保持、既存の個別取り決めを検証
- [ ] 許可されたデータ項目のみを抽出するETLの自動テスト
- [ ] 同一資本グループをまとめた独立事業者数の判定
- [ ] 集計セル抑制、優越寄与、少数件数、差分・時系列攻撃の対策
- [ ] 価格/コスト/需要データ公開に対する競争法チェック
- [ ] 顧客別与信を一般Benchmark利用権と分離
- [ ] Privacy Policy、Terms、DPA、商談資料、注文書の表現整合
- [ ] 変更通知、受諾ログ、バージョン履歴、旧版アーカイブ
- [ ] データ保有期間、削除、バックアップ、終了後の残存権限を定義
- [ ] フィンランドを中心に対象法域のデータ保護・競争法に詳しい弁護士の承認

## 6. 原文の良い点・維持する価値がある方針

1. 現行Termsの`solely`と新しい横断利用目的の衝突に気付いている点は重要。
2. TermsとPrivacy Policyの整合性、受託処理者としての制約を問題化している点は適切。
3. 公開ベンチマークと顧客別識別可能な与信・分析を分離する発想は有用。
4. 与信を申込・受諾の行動をトリガーとする点は、無断スコアリング回避の方向として妥当（ただし別契約が必要）。
5. 競争法上の価格協調の懸念を既に§8で挙げている点は正しい。ただし弁護士確認リストにとどめず実装要件に引き上げるべき。

## 7. 外部法令・ガイダンス（2026-11-23確認）

- GDPR（EU 2016/679）。Art. 4, 5, 6, 12–14, 21, 22, 28, 35、Recital 26など。https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/
- EDPB：Anonymisation / pseudonymisation（匿名化済み情報と仮名化情報の違い）。https://www.edpb.europa.eu/topics/ai-and-technology/anonymisation-pseudonymisation_en
- EDPB：Guidelines 1/2024 on legitimate interest（利益衡量等）。https://www.edpb.europa.eu/system/files/2026-11/edpb_guidelines_202401_legitimateinterest_v2_en.pdf
- 欧州委員会：GDPR principles and purpose limitation。https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en
- EU Data Act (EU 2023/2854)、特にArt. 13（適用範囲・要件は個別評価）。https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32023R2854
- EU 2023 Horizontal Guidelines：競合間情報交換、集計度、情報の新しさ、戦略的価値。https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:52023XC0721(01)

## 8. 留保

この資料は提出ドラフトの**問題点レビュー**であり、最終的な法的意見書ではない。とりわけ、元ドラフトが引用する`src/app/[locale]/...`の実コード、利用契約の変更権限、DPAの文言、POS・スタッフ・顧客の実際のデータ構造、フィンランド法上の規制適用、与信提供者の役割については原資料が提出されていないため断定していない。公開前に実資料ベースで照合すること。
