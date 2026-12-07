# Dealum 提出用 — フォーム項目別の回答

作成: 2026-12-04
用途: EE Startup Code 申請（Dealum プラットフォーム）
元原稿: [08-startup-code-pitch.md](08-startup-code-pitch.md)（長文版）
添付: [09-attachment-capture-guide.md](09-attachment-capture-guide.md)

> ⚠️ **Dealum の実際のフォームは Startup Estonia が項目を選んで構成している**ため、
> 下記と完全に一致しない可能性がある。**項目名が違えば近いものに流用し、
> 無い項目は飛ばす**。文字数制限がある項目は「短い版」を使う。
>
> 🔴 **提出直前に数値を再集計すること**（注文は毎日増える）。
> 本文の数値は **2026-12-04 時点**。
>
> 🔴 **集計の前提（これを外すと数字が膨らむ）**:
> ①`test` / `sciometa` を含む組織を除外 ②`status='cancelled'` を除外
> ③**スウェーデンの移行データを除外**（`country='SE' AND source IS NULL` の
> **8,488件**は Washoku TOMO の過去データ移行で実稼働ではない）
> ④EUR と SEK を合算しない ⑤金額列は `orders.total`
>
> 年換算 GMV は **trailing 90日 × 4 = €4.4M**。
> 「€4.8M」は11月単月×12の run-rate で**別物**。申請書は **€4.4M** を使う。

---

## 0. Dealum の流儀

調査の結果、Dealum は**長文を貼る場所ではない**。

- **One-liner は1文**。公式の型: `[社名] is developing [提供物] to help [対象] [課題を解決] with [独自性]`
- Problem / Solution / Business / Market / Accomplishments は**各1〜3文**
- 長い説明は**ピッチデッキと添付に逃がす**
- 「**空の財務欄は、小さい数字より多くの疑問を生む**」— 数字は小さくても埋める

→ 08番の長文は**添付の素材**として温存し、フォームには下記の短い版を入れる。

**§1〜§2 は 2026-12-06 の提出時に実際にフォームへ入れた文面。**
再提出・第2段階・ドイツ申請でそのまま流用できる。

---

## 1. 実フォームの設問（2026-12-06 提出時に実在を確認）

> 🔴 **下記は推測ではなく、実際にフォームに出た設問**。
> 以降は提出した文面そのもの。再提出・第2段階で流用する。

### 1.1 Reason for applying for the Startup Status

**選択**: `We are a non-EU based company wanting to relocate our founders and/or employees to Estonia`

🔴 **1番目（既にエストニアに登記済み・非EU市民の雇用のため）を選ばないこと。**
OÜ はまだ存在せず、目的は雇用ではなく**創業者本人の移住**。

### 1.2 Is your company registered or incorporated?

**Yes** → §10 の登記情報を記入（Sciometa Oy / 3521767-2 / Finland / 2025-04-06）

※ 設問が「**エストニアに**登記済みか」に限定されている場合のみ No。
文言を読んで判断する。

### 1.3 Company stage

**選択**: `Scaling Stage`

本番稼働・€4.4M・解約ゼロなので **Idea / MVP は実態より低すぎる**。
Product-market fit も「検証済み」段階を指すので、既に成長局面にある当社は Scaling が正確。

### 1.4 One-liner

> フォームの指示: 「**マーケティング文ではなく説明的な文**」
> 型: `(Company name) is developing (a defined offering) to help (a defined
> audience) (solve a problem) with (secret sauce)`
> → 優位性の主張（"no competitor does this" 等）は**ここに書かない**。

```
Sciometa is developing an all-in-one restaurant platform to help independent
restaurants in Europe run ordering, payment and legally compliant receipts
across multiple countries, by resolving each country's cash-register and VAT
rules from configuration rather than separate country-specific software.
```

**短縮版**
```
Sciometa is developing an all-in-one restaurant platform to help independent
European restaurants handle ordering, payment and country-specific
cash-register compliance from a single system.
```

---

## 2. 提出した本文（英語・そのまま再利用可）

### 2.1 Summarize the problem you're solving（2〜3文）

```
A restaurant that wants guests to order for themselves, take bookings, run
staff rotas and stay within the tax law of its country has to buy each of
those as a separate product, from a separate vendor, with no shared data.
The problem gets worse at a border: every country polices restaurant tills
differently, so a restaurant operating in two countries needs two different
till systems. The global vendors do not implement these small-market rules,
and the local vendors each cover one country.
```

3文の役割: ①ベンダーの分断 ②国境で悪化 ③誰も解いていない理由。

### 2.2 What are people forced to do today

```
They buy five or six products and keep them in sync by hand. A typical
customer we take on was running one system for the till, another for QR
ordering, a booking widget from a third vendor, a spreadsheet or a paper
rota for staff, and a website built years ago by someone they can no longer
reach — so the same menu and the same prices are maintained in five places,
and they drift apart.

For compliance most of them rely on their accountant to catch problems after
the fact, because their till cannot produce what the tax authority asks for.
Restaurants operating across a border simply run two separate businesses in
software terms, with no combined view of either.

The alternative many choose is to do nothing: no self-ordering at all, so
guests queue at the counter and the staff take every order by hand. That is
the real competitor — not another POS vendor, but the status quo.
```

🔴 **要点**: 競合は他社POSではなく**現状維持**。
これが客単価 +19%・品数 2.5倍のデータと直結し「なぜ今変えるのか」の根拠になる。

### 2.3 Describe your solution（平易な言葉で）

> 設問の指示: 「**読者がこの分野を何も知らない前提で**」
> → NFC / ESL / DSFinV-K 等の用語を使わない。

**提出した版**
```
Sciometa is one system for everything a restaurant needs to take an order and
get paid. Guests order at a kiosk, by QR code or by tapping a tag; the kitchen
sees it on screen; the guest is messaged when the food is ready. Bookings,
gift cards, staff rotas and the restaurant's website run on the same system,
so the menu is entered once. Tax rules differ in every country, so we store
them as settings — one product serves four countries.
```

**さらに短い版**
```
One system for everything a restaurant needs to take an order and get paid —
kiosk, QR and tap ordering, kitchen screens, bookings, gift cards, staff rotas
and its website. Tax rules differ by country, so we keep them as settings:
one product serves four countries.
```

🔴 **最終文は必ず残す。**「税ルールを設定として持つので1製品で4カ国」が
差別化の核心で、削ると他社と見分けがつかなくなる。

### 2.4 Prototype / beta / MVP のタイミング

```
All three are long behind us. We have been charging customers since 2025 and
the platform has been running in production for about eighteen months.

The first paying restaurant went live in July 2025. Since then the system has
processed 108,036 orders and roughly EUR 4.4M a year in payments across 28
locations in Finland and Estonia. The company itself was only registered in
April 2025, so the whole thing — product, four countries' tax compliance and
this customer base — was built in about twenty months.

What we are building now is not the first version. It is the payment layer
that turns the volume already flowing through us into revenue.
```

**「もう終わっている」で止めない。** 今なにを作っているかを示さないと
「完成したので終わり」に読める。

### 2.5 Is your MVP ready for users?

**Yes**

### 2.6 Three things you're focusing on as a CEO

```
1. Turning payment volume into revenue.
EUR 725,000 of card payments flow through the platform every 90 days, but
each restaurant still holds its own card contract, so we earn almost nothing
on it. Six customers account for 90.6% of that volume and all six have been
with us nine months or more. Moving them onto our own payment rail is the
single largest revenue step available, and it is six conversations rather
than a marketing campaign.

2. Making self-ordering the default, not the add-on.
Guests who order for themselves spend 19% more and buy 2.5x more items than
guests served at the counter. That is the argument that actually sells the
platform, so my job is to get it in front of every restaurant we already
serve and every tenant in the food courts we are entering.

3. Opening the Baltics from Tallinn.
Estonia is already our second largest market and needs no cash-register
certification, so deployment is immediate. I am relocating to run product
and sales from there, with Latvia and Lithuania next.
```

🔴 **①を筆頭にした理由**: MRR €2,055 に対し取扱高 €4.4M という状態は、
放置すると「売れていない会社」に見える。**先に最大の打ち手として提示**すれば
弱点が計画に変わる。③は Why Estonia と接続する。

### 2.7 Relevant experience（創業者個人）

```
Founder and sole developer of Sciometa. I built the entire production
platform — the backend, the management dashboard and the apps for point of
sale, guest ordering, kiosks and kitchen displays — and it now processes
around EUR 4.4M a year across 28 restaurant locations in Finland and Estonia.

The work that matters most here is regulatory: I implemented the cash-register
and VAT law of four countries by reading each country's legislation directly,
rather than paying a certification vendor. That includes Germany's full
tax-office export, built in-house and verified automatically.

I have run this as a solo founder since April 2025 — product, sales, support
and compliance — with no outside investment. Customers are won by referral
within Nordic Japanese and Asian restaurant networks, which is the same
network I will sell into from Tallinn.
```

**コード行数は書かない。** 「200万行」は作業量の話に聞こえ、
成果（€4.4M・28拠点）のほうが評価されやすい。

### 2.8 Other commitments limiting involvement

🔴 **12/08 のフィンランド在留資格の件はここに書かない。**
Startup Committee が審査するのは**事業の適格性のみ**で、
在留資格の可否は第2段階（PPA）の管轄。この設問が想定しているのは
**副業・学業・他社役員**。隠すのではなく**設問の趣旨に沿って答える**。
経緯の説明は第2段階で必ず行う（→ [07番 §4](07-self-filing-review.md)）。

🔴 **従業員がいるため「sole founder / only person」とは書けない。**
Akihiro Tanaka 氏が 2025-06-13 から常勤雇用（→ §2.9）。

```
No. Sciometa is my only business and my full-time occupation — I have no
other employment, no studies, and no board or advisory roles elsewhere.
Relocating to Tallinn is a commitment to run the business from Estonia
full-time, not to add it alongside something else.
```

※ 登記簿上の**補欠取締役（Deputy member）Miho Yano** が実務に関与しない場合は
以下を足す:
```
The company's registered deputy board member holds that position for
statutory reasons only and is not involved in day-to-day operations.
```

### 2.9 Relevant experience — Akihiro Tanaka（従業員）

🔴 **書類と食い違わせない。** 雇用契約書と職務評価書
（`~/Documents/Sciometa/Employee/AkihiroTanaka/`）では、
最低賃金等級を決める目的で**「指示に基づく作業・アーキテクチャ責任なし」**と
明記されている。これは法的分類であって貢献の否定ではないが、
**誇張するとこの書類と矛盾する**。

確認済みの事実:

| 項目 | 値 |
|---|---|
| 職位 | Software Developer |
| 雇用開始 | **2025-06-13**（継続雇用・試用期間なし） |
| 形態 | 常勤・週37.5時間・無期 |
| 適用協約 | ICT-alan työehtosopimus toimihenkilöille（一般拘束力） |

```
Software developer at Sciometa since June 2025, full-time and permanent.

He works on the production platform — implementing features, testing and
fixing defects, and maintaining the live system that today processes around
EUR 4.4M a year across 28 restaurant locations. Working on software that
handles real money and legally regulated receipts means every change has to
be correct the first time.

He is employed under the Finnish ICT sector collective agreement, and has
been with the company continuously for over eighteen months — through the
period in which monthly volume grew roughly ninefold.
```

**未確認**: 学歴・前職・主担当プロダクト。分かれば具体化できる。

---

### 2.10 Customers and market（長文版・改行なし／貼り付け用）

> 🔴 **各ブロックは1文につき改行を入れていない。** フォームに貼ると
> 自動で折り返されるので、手で入れた改行は段落を壊す。そのまま貼ること。

#### Who are your customers?

```
Independent restaurants and small chains in Europe, typically one to five locations, run by the owner with no IT staff. Today they are concentrated in Japanese and other Asian restaurant networks across the Nordics and Baltics, where owners know each other and recommend tools to each other — which is how almost every customer has reached us.

There are two kinds of user inside each restaurant: the staff, who work the till, the kitchen screen and the rota, and the guests themselves, who now place roughly a quarter of all orders without talking to anyone.
```

**顧客（買う人）とユーザー（使う人）を分けている** — 設問が "customers and users"
と両方聞いているため。客自身がユーザーの26.4%という点は他のPOSにない構造。

#### Who desperately needs your product?

```
Food court and market hall tenants. A shared table belongs to no single restaurant, so no tenant can put a QR code on it alone — they have no way to take an order from a guest sitting ten metres away. We are live at Train Factory in Helsinki for exactly this reason: the tenants asked for it.

Close behind are restaurants operating across a border, who today run two separate till systems that never reconcile, and any restaurant losing covers to the queue at peak. Guests who order for themselves spend 19% more and buy 2.5x more items, so every hour of queue is measurable lost revenue.
```

**「desperately」に正面から答えている** — 便利ではなく**構造的に手段がない**層を挙げる。
Train Factory を根拠に入れたのは「テナント側から依頼された」事実が需要の強さを示すため。

#### How fast is the market growing and why will it be big in ten years?

```
Labour costs keep rising while staff are hard to find, so self-ordering moves from nice-to-have to necessary. Tax authorities keep tightening what a till must do — Sweden makes the filing the software vendor's own legal duty from 2027, Germany already requires a certified security chip.

Each tightening removes vendors from the market rather than adding them. In ten years the local vendors who cannot file the paperwork will be gone, and the global players still will not have built it, because these markets are too small individually — but together they are real.
```

🔴 **市場規模ではなく「競合が減る」構造で説明している。** 小さい市場でも成立する論理。

#### What is your unique value proposition?

```
One product legally sellable in four countries, where everyone else has one or none. Competitors build a separate product per country; we store the tax rules as settings.

We also bundle what others sell separately — self-ordering, till, bookings, gift cards, staff rotas and the website, with the menu entered once. And the shared-QR food court, one code reaching every tenant in the hall with the listing rotating hourly, no competitor offers at all.
```

#### What is the competitive advantage? Why hard to duplicate?

```
Others treat regulation as a cost to minimise and either pay a certification vendor or skip the market. We read each country's legislation directly and built the compliance ourselves, including Germany's full twenty-file tax export.

That is about a year of work before a newcomer can legally sell in all four — and it does not stay still, since every Swedish release needs a fresh filing. They would also have to rebuild the whole restaurant stack around it, because the value is in the parts sharing one dataset.
```

🔴 **冒頭を「他社は規制をコストとみなす」にした** — 設問が「他社が分かっていないこと」
なので、**認識の違い**を最初に置くのが答えになる。

#### Please list your competitors

```
Regional: Fiest (Nordics, charges a percentage of revenue), WaiterAid (Sweden, bookings), and local single-country till vendors.

Global: Toast, Square, Lightspeed — strong products, but they do not implement Nordic and Baltic cash-register rules or serve these languages.

What customers use today: a separate vendor per function, the accountant catching compliance problems afterwards, and most commonly nothing at all — guests queue and staff take every order by hand. The status quo is our real competitor.
```

🔴 **「現状維持が本当の競合」は削らない。** 客単価+19%のデータが
「なぜ今変えるのか」の答えになり、他の設問とも一貫する。

---

### 2.11 Business model and costs（長文版・改行なし／貼り付け用）

> 🔴 **金額の一部は未確定。** ホスティング費・1店舗あたりの原価は
> 実額を会計から確認して埋めること（下記 🟡 印）。
> **推測値をフォームに書かない** — 後で財務資料と食い違う。

#### Summarize the business model. How do you make money?

```
A monthly subscription per restaurant location, plus revenue on the payments we process. Subscriptions are EUR 29, 90 or 149 per location per month depending on the modules used, with add-ons for staff scheduling. Recurring revenue is currently about EUR 2,055 per month.

That subscription is deliberately priced to win the installation rather than to carry the business. The volume already flowing through the platform — roughly EUR 4.4M a year — is where the economics actually are, and moving that onto our own payment rail is the next step.
```

🔴 **MRR €2,055 を隠さない。** 取扱高 €4.4M と並べて
「**意図的に安く入れて決済で回収する**」という戦略として示せば、
弱点が計画に変わる。隠すと財務資料との照合で破綻する。

#### How do you plan to acquire more customers?

```
Almost every customer so far has come by referral inside Japanese and other Asian restaurant networks in the Nordics and Baltics, where owners know each other. Acquisition cost in that network is close to zero, and the same network exists in every European city — which is what makes it repeatable rather than a one-off.

Food courts are the second channel and they compound: once a shared QR code is live on the tables, every tenant in the hall is a warm prospect who can already see the system working. Train Factory in Helsinki is the first of these. Estonia is the third — three Tallinn locations are already live, and Latvia and Lithuania are reachable from there.
```

#### Cost structure

```
People are the largest cost at roughly 60–65% of the total — the founder and one full-time developer. The second is our office in Helsinki at EUR 1,450 a month excluding VAT, which also serves as our server room and as the place customers come to see the system running. Cloud infrastructure and external APIs are small by comparison, in the low hundreds of euros a month.

The structure matters more than the amounts: almost none of it varies with customer count. Everything runs on one multi-tenant deployment, so adding a restaurant adds database rows rather than servers — 144 organisations and 217 locations currently share a single system. Customer acquisition cost is close to zero, because growth comes by referral with no sales team and no paid marketing.
```

**確認済みの実額**

| 区分 | 月額（税抜） | 割合 |
|---|---|---|
| 人件費（開発者1名・雇用者負担込み） | €3,500〜4,500 ※推計 | **60〜65%** |
| **オフィス兼サーバールーム（Helsinki）** | **€1,450**（確定） | **22〜26%** |
| ホスティング・外部API | €235〜540 ※推計 | 4〜8% |
| 会計・事務 | €100〜300 ※推計 | 2〜4% |
| **合計** | **約 €5,300〜6,800** | |

🟡 **推計の内訳**（実額は請求書で確認すること）:
Supabase **7プロジェクト**稼働（POS / ScioWeb / recipe / accountant / shift /
SciometaLink / chairsome）で Pro $25×7 ≒ $175。POS本番DBは **1.67GB** で
8GB枠内だが帯域超過の可能性。Vercel $20〜。
**AI API（Anthropic / OpenAI）が最も振れる** — 月€30〜150。
創業者自身の役員報酬は上表に含めていない。

#### Main cost drivers

```
Three, in order. First, people — the only way to move faster is more developers, and in the Baltics that is also the first hire we will make. Second, premises: the Helsinki office is a fixed EUR 1,450 a month regardless of how many restaurants we serve, so it is pure operating leverage — the same room supports ten customers or a hundred. Third, the regulatory work, which never finishes, since every release in Sweden requires a fresh filing and Germany's rules keep moving.

Cloud hosting is the only cost that grows with success rather than with headcount, and it grows with transaction volume rather than customer count.
```

🔴 **オフィスを弱点として書かない。** €1,450 は顧客数に関係なく固定なので、
**スケールするほど1店舗あたりが下がる = operating leverage** として書く。
加えて Hietalahden Kauppahalli は**顧客が実機を見に来られる場所**で、
紹介ベースの営業と整合する。

🔴 **移住後もヘルシンキのオフィスは維持する**（2026-12-06 決定）。
FI の25店舗と開発者1名が残るため。委員会に移住後のコストを問われたら
「**タリンの拠点は追加であって置き換えではない**」と答える。
→ Why Estonia（§6）の「FI顧客を失わない」という主張とも一貫する。

#### What is hindering your growth potential?

```
The honest answer is that the company is one person building the product and one person selling it, and those are the same person. Everything has been built without outside investment, which has kept us independent but has capped how fast we can move.

The second constraint is regulatory rather than commercial: we cannot enter a market until the compliance work for it is finished, so expansion runs at the speed of legislation, not of sales. Germany is built and waiting for its first location for exactly this reason.

The third is that our pricing has not yet captured the value we create. We process EUR 4.4M a year and earn 0.6% of it, where comparable platforms earn around 3%. That is a problem we understand and have a concrete plan for, but it is the reason revenue lags usage today.
```

🔴 **この設問では正直に書く。** 成長阻害要因を聞かれて
「特にありません」と答えると、**事業を理解していないと見なされる**。
3点とも**自分で認識していて打ち手がある**形で書くと、弱点が計画に変わる。

---

### 2.12 Finance（🔴 調達しない方針）

**2026-12-06 決定: 外部調達はしない。** Dealum の Finance 欄は
「**deal rooms（投資家）にのみ表示**」とフォームに明記されており、
**Startup Committee の適格審査の材料ではない**。

| 欄 | 入力 | 理由 |
|---|---|---|
| **Capital seeking (€)** | **1000** | 🔴 **必須・最小値1000**。実態に最も近い |
| Investment instrument | 選択必須なら最も拘束力の弱いもの | — |
| **Pre-money valuation** | **空欄のまま** | 🔴 下記 |
| Cap table | `sciometa-cap-table.xlsx` を添付 | 作成済み |

🔴 **Pre-money valuation は可能な限り書かない。**
数字を入れると根拠の説明義務が生じる。MRR €2,055 に対し
**高く書けば根拠を問われ、低く書けば自ら価値を下げる**。どちらも不利。

**補足欄があれば添える文面**:
```
Not actively raising. The company has been funded from its own revenue since incorporation and has no outside investment. This field has been set to the minimum permitted value because it is required.
```

### なぜ「調達しない」が有利か

審査基準は **Innovation / Scalability / Global potential / Team capability /
MVP readiness** の5つで、**資金調達は含まれない**。却下理由の上位4つにも入らない。

むしろ当社の場合、**受けていないほうが強い**:

> 設立20ヶ月・1人・**外部投資なし**で €4.4M / 28拠点 / 4カ国の規制対応に到達

これは**資本効率と実行力の証明**になり、Team capability の評価に直結する。
投資を受けていれば「資金があったからできた」になる。
紹介ベースで顧客獲得コストがほぼゼロという構造とも一貫する。

🔴 **デッキ・ピッチ本文の "No outside investment has been raised" と
必ず整合させること。** ここで調達額を書くと矛盾する。

### Cap table の内容（`sciometa-cap-table.xlsx`）

| Shareholder | Role | Shares | Ownership |
|---|---|---|---|
| Kenji Yano | Founder, Managing Director, Board member | **100,000** | **100.0%** |

**注記5点を同梱**（投資家が最初に見るのは希薄化要因なので先回りする）:
①外部投資なし・自社売上で運営 ②**ストックオプション/転換社債/SAFE/転換権付融資は一切なし**
③**資本金€0.00 の説明**（2019年に最低資本金要件が撤廃されたので正常）
④**Miho Yano は補欠取締役だが株式を保有していない**（登記簿との突合に先回り）
⑤出典: PRH 発行の登記簿抄本（2025-07-22）

---

### 2.13 Strategy（長文版・改行なし／貼り付け用）

#### How many employees in Estonia in the first 6–12 months?

```
Two. A developer in the first six months, and a customer-success person for the Baltic market in the following six, both funded from the Estonian entity's own revenue rather than from a raise. I will be the third person on the ground myself.

We have deliberately stayed small — one full-time developer alongside the founder has been enough to build and run the platform so far — and we would rather hire two people who can carry a market than five who need managing.
```

#### What have you achieved so far?

```
The company was registered in April 2025 and the first paying restaurant went live in July 2025. Since then the platform has processed 108,036 orders and currently runs at roughly EUR 4.4M a year in payment volume across 28 locations in Finland and Estonia, with recurring subscription revenue of about EUR 2,055 a month.

We implemented the cash-register and VAT law of four countries — Finland, Estonia, Sweden and Germany — including Germany's full twenty-file tax-office export, built in-house and verified automatically against the official reference. No customer that reached real production use has ever left; eight organisations have been live nine months or more and the longest has run for seventeen consecutive months.

We entered Estonia in September 2026 and it is already our second largest market. All of this has been done without outside investment.
```

#### Most important metrics, and the last six months

```
We follow four numbers: processed payment volume, active locations, churn, and the share of orders placed by guests rather than staff. Subscription revenue matters less to us right now than volume, because volume is what the payment business will be priced on.

Processed volume, EUR, by month:
Jun 266,586 · Jul 296,574 · Aug 357,869 · Sep 309,893 · Oct 392,924 · Nov 402,420

That is +51% over six months, an average of 8.6% month on month compounding. September fell 13% against August — a genuine dip, not a seasonal artefact we can explain away — and the following month recovered to a new high.

Active locations went from 10 to 24 and active organisations from 9 to 18 over the same period. Churn among customers in real production use is zero. Guests now place 26.4% of all orders themselves, and those orders average EUR 36.85 against EUR 30.98 taken by staff — measured inside the same four restaurants, so the difference is the channel and not the venue.

Customer acquisition cost is effectively zero: every customer so far has arrived by referral, with no sales team and no paid marketing.
```

🔴 **9月の -13% を隠さない。** 下げ月を含むグラフのほうが信用される。
「翌月に最高値を更新した」まで書けば、むしろ回復力の証拠になる。

#### Next milestones

```
Q1 2027 — Estonian company registered and the three Tallinn locations moved onto it, so the entity has revenue from its first month. I relocate to Tallinn.

Q1–Q2 2027 — First payments migrated onto our own rail. Six customers account for 90.6% of the EUR 725,000 of card volume that passes through us every 90 days; moving even half of them takes our take rate from 0.6% toward 3%, worth over EUR 120,000 of additional annual revenue on today's volume alone.

Q2 2027 — First German location live. The compliance work is already finished and tested, so this is a sales milestone rather than a build one.

Q2–Q3 2027 — First developer hired in Tallinn. Two further food court halls live on shared-QR, using Train Factory as the reference.

Q4 2027 — First Latvian or Lithuanian location, deployed from Tallinn with no new compliance work required.
```

#### What might go wrong?

```
The most likely failure is that the payment migration stalls. It depends on six restaurants agreeing to change a provider they already have a working relationship with, and if they decline the revenue stays at 0.6% of volume while the costs do not. We would still have a growing, loved product that does not make enough money.

A regulator could also move faster than we can. Sweden's 2027 rules make the filing the vendor's own legal duty, and if we were ever late with a declaration our Swedish customers could not legally trade on our system. That risk is permanent rather than one-off.

Key-person risk is the honest one. One person wrote the platform and knows the fiscal implementations. If I were unavailable, the company would keep running but would stop moving — which is precisely why the first Estonian hire is a developer rather than a salesperson.

Finally, a global vendor could decide the Nordics and Baltics are worth doing properly. We think that is unlikely, because the markets are small individually and the work is unglamorous, but it is the scenario that would hurt most.
```

🔴 **設問が "a test of imagination, not confidence" と言っている。**
「特にありません」や楽観論は**想像力の欠如**と読まれる。
4点とも**自分で認識していて手当てがある**形で書く。

#### Which companies would be most likely to acquire you?

```
Three kinds. The most likely is a payment company — SumUp, Nets or Viva — because the restaurant till is where card volume originates and owning it removes an intermediary. We already integrate all three.

The second is a Nordic or Baltic restaurant software company such as Fiest, for which we would be a way into three further countries with the compliance already built.

The third is a global POS vendor — Toast, Square or Lightspeed — entering the Nordics and Baltics. For them the attraction is not the customer base but the four-country regulatory implementation, which is the part they would otherwise have to build and maintain themselves.
```

#### Lowest offer you would accept for an exit in 3 months

```
I would not sell in three months at any realistic price. The platform is roughly twenty months old, processes EUR 4.4M a year and is about to open two new markets — selling now would price it on today's EUR 2,055 of monthly subscription rather than on the volume already flowing through it, which is where the value actually sits.

If the question is what number would make me consider it: an offer that values the company on the payment volume it processes rather than on current subscription revenue, which is an order of magnitude apart. Short of that, the honest answer is that I am relocating to Estonia to build this, not to sell it.
```

🔴 **数字を書かない判断。** MRR €2,055 で評価されると不当に安くなり、
高い数字を書けば根拠を問われる。**評価の「基準」を提示する**のが最も強い答え。
最終文で**移住の意思**に接続し、Why Estonia と一貫させている。

---

## 3. Traction（最重要・数字で）

```
Live and processing real money. Measured from the production database on
4 December 2026:

- Annualised GMV (EUR markets): ~EUR 4.4M
- November 2026 alone: EUR 402,420 processed
- Growth: 9.0x in fourteen months (EUR 44,873 in Sep 2025 → EUR 402,420 in
  Nov 2026), close to monotonic
- 28 live locations — 25 Finland, 3 Estonia; a further pilot in Sweden
- 108,036 orders processed since launch; 38,841 in the last 90 days
- Churn among customers in real production use: zero. Eight organisations
  live 9+ months, the longest 17 consecutive months.
- The company was registered on 6 April 2025, so all of the above was built
  in roughly twenty months, without outside investment.
- 26.4% of all orders are placed by the guest with no staff involvement
  (19.4% self-service kiosk, 7.0% QR on the guest's own phone) — evidence
  the self-ordering products are used, not just demonstrated.

Estonia is already the second largest market by volume: Fukuoka style OÜ
runs three Tallinn locations on the platform, EUR 263,671 processed in the
last 90 days, live since September 2026.
```

---

## 4. Business model / Financials（→ 提出文面は §2.11）

🔴 **空欄にしない。** 小さい数字でも埋めるほうが信頼される。

```
Subscription per location plus payment revenue. Tiers (net of VAT): Basic
EUR 29, Standard EUR 90, Premium EUR 149 per location per month, with
add-ons. Recurring revenue is approximately EUR 2,055 per month.

That is deliberately small against the EUR 4.4M of volume the platform
processes: the subscription is priced to win the installation, and the
expansion is in the payment leg. Card transactions are already ~71% of
volume (~EUR 725,000 per 90 days) but each restaurant holds its own acquirer
contract. Sciometa earns ~0.6% of processed volume today against ~3% for
comparable platforms, and 90.6% of that card volume sits with six
organisations — six commercial conversations, not a market campaign.
```

---

## 5. Market（→ 詳細は §2.10）

```
Independent and small-chain restaurants in Europe, concentrated today in
Japanese and other Asian restaurant networks where operators know each other
and acquisition happens by referral. Competitors are Fiest and WaiterAid
regionally, and Toast, Square and Lightspeed globally — the latter weak on
Nordic and Baltic fiscal regulation and on multilingual guest ordering.
Our wedge is the combination no one else carries: four national fiscal
regimes, 15 guest languages, and the whole restaurant stack in one contract.
```

---

## 6. Why Estonia

🔴 **移住意思を必ず含める。**「国外から会社を運営するためのビザではない」と
明記されているため、これが抜けると却下理由になる。

```
Estonia is not a fallback. It is already our second largest market by
processed volume, and three Tallinn locations are live today — the Estonian
entity takes that business over directly, so it generates revenue from its
first month rather than starting as a shell.

It is also the only country from which the existing base survives: 24 Finnish
locations depend on this platform daily and Tallinn is two hours from
Helsinki by ferry, so support quality holds. Estonia operates no cash-register
certification regime, so deployment is immediate, and Latvia and Lithuania
are reachable next.

I intend to live in Tallinn and run product development from Estonia. The
Estonian company will do real work — development, sales and support for the
Baltic market — not hold a registration. The Helsinki office stays open and
the Finnish company keeps operating, so this is an additional base rather
than a relocation of the business away from somewhere else.
```

---

## 7. Team

```
Founder and sole developer to date. I wrote the production system:
approximately 593,000 lines of TypeScript (backend, API, dashboard) and
1,369,000 lines of Dart across the Flutter apps (POS, guest ordering, kiosk,
kitchen and customer displays).

More relevant than volume is what it required: implementing the cash-register
law of four countries from primary sources — Swedish SKVFS regulations,
German KassenSichV and DSFinV-K, the Estonian VAT Act on single-purpose
vouchers — rather than delegating to a certification vendor.

First hires in Estonia: a developer and a customer-success person for the
Baltic market, funded by the Estonian entity's revenue.
```

---

## 8. Accomplishments

```
- Built and shipped a platform now processing ~EUR 4.4M annualised across
  three countries, as sole developer
- Implemented four national fiscal regimes, including Germany's full
  DSFinV-K 2.3 export in-house (140 automated tests green)
- Grew processed volume 9.0x in fourteen months with zero churn among
  production customers — from a company registered in April 2025, with no
  outside investment
- Entered Estonia in September 2026; it is now the second largest market
```

---

## 9. Media / 添付

フォームの Media 欄・添付欄に入れるもの。
「**動画は短く、製品が何をするかに絞る**」のが Dealum の推奨。

| # | 資料 | 形式 |
|---|---|---|
| 1 | **実店舗の稼働動画（31秒）** | `sciometa-kiosk-tokyo-street.mp4` ★最有力 |
| 2 | Traction Record | Artifact URL |
| 3 | Technical Annex | Artifact URL |
| 4 | SciPOS 製品ツアー | https://www.youtube.com/watch?v=ufwXSbPpXGY |
| 5 | Shift App 製品ツアー | https://www.youtube.com/watch?v=-7prs42Vsbg |
| 6 | スクリーンショット3枚 | `ReactRestaurantPOS/public/user-manual/application/` |

**動画の英語注釈は [09番 §2](09-attachment-capture-guide.md) にある**ものを添える。

---

## 10. 既存法人の登記情報 ✅ 確認済み

公式FAQ: 「自国の商業登記簿に既に登記されている場合、
**申請フォームでその登記情報を記入するよう求められる**」。

出典: `~/Documents/Sciometa/Documents/Establishment/Sciometa_Oy_Certificate.pdf`
（PRH 発行の**英語版** Trade Register 抄本・2025-07-22 取得）

| 項目 | 値 |
|---|---|
| 法人名 | **Sciometa Oy** |
| **Business ID（Y-tunnus）** | **3521767-2** |
| 登記日 | **06.04.2025** |
| 法人形態 | Limited company（Oy） |
| 登記上の所在地 | Helsinki, Finland |
| 株式数 | 100,000 shares |
| 資本金 | €0.00 |
| 決算期 | 01.04 – 31.03（初回: 26.03.2025 – 31.03.2026） |
| 代表権 | Managing Director が単独で代表 |
| 役員 | Kenji Yano（取締役 / Managing Director）、Miho Yano（補欠取締役） |

### ✅ 英語版の登記簿が既に手元にある

PRH 発行の**英訳付き抄本**なので、**宣誓翻訳も再取得も不要**。
そのまま添付できる。

### 🔴 2点、申請で意識すること

**① 設立20ヶ月で €4.4M — これはピッチで使っていない強い材料**

会社の登記は **2025-04-06**。本番の最初の注文が 2025-07 なので、
**設立から約20ヶ月、稼働から17ヶ月で年換算 €4.4M に到達**している。
Startup Visa の「設立10年以内」要件を大きく下回るうえ、
**成長の速さそのものが評価材料**になる。
→ §4 Traction と §9 Accomplishments に反映済み。

**② 資本金 €0.00 をどう説明するか**

フィンランドは 2019 年に Oy の最低資本金要件を撤廃しているので**適法**。
ただし委員会や PPA が「資本金ゼロの会社」と受け取る可能性はある。

**説明の方針**（聞かれたら）:
> Finland abolished the minimum share capital requirement for private
> limited companies in 2019, so a nominal figure is normal here and says
> nothing about the business. What the company actually carries is in the
> operating record: EUR 4.4M annualised processed volume, 28 live locations
> and 108,036 orders, built without outside investment.

🔴 **エストニアの株主ルート（€65,000 投資）を使う場合は別問題**。
そちらは実際に資金を入れる必要がある。→ Startup Visa が通れば不要。

## 11. 提出前チェックリスト

- [ ] 🔴 **数値を再集計**（§3 と §4。注文は毎日増える）
- [x] オフィス実額 — ✅ **€1,450/月（税抜）**。Helsinki・サーバールーム兼用（§2.11）
- [ ] 🟡 **残りのコスト実額を確認**（§2.11）— Supabase 7プロジェクトのプラン /
      AI API の月額（最も振れる）/ 役員報酬の計上有無。
      **割合(%)で書けば推計でもほぼ外さない**。金額は実額確認後に書く
- [x] Y-tunnus と設立日 — ✅ **3521767-2 / 2025-04-06**（§10）
- [x] 英語版の登記簿 — ✅ **PRH 発行の英訳付き抄本が手元にある**（再取得不要）
- [x] ~~フォームの実際の項目名を確認~~ → ✅ **§1〜§2 に実際の設問と提出文面を記録済み**
- [ ] 文字数制限のある項目は「短い版」に差し替え
- [x] 顧客名の実名掲載 — ✅ 許可取得済み
- [x] 動画の添付許可（Tokyo Street） — ✅ **許可取得済み（2026-12-04）**
- [x] 動画のファイル名変更 — ✅ `sciometa-kiosk-tokyo-street.mp4`
- [x] **Cap table** — ✅ `sciometa-cap-table.xlsx` 作成済み（§2.12）
- [ ] 🔴 **Pre-money valuation は空欄のまま出す**（§2.12）
- [x] YouTube 2本の公開設定 — ✅ 公開確認済み
- [ ] 🔴 **フィンランドの経緯には触れない**（Startup Code は事業の適格性のみ。
      経緯は第2段階の在留許可申請で説明する）

---

## 12. 提出後

1. 認定書＋固有の application code を受領（**有効8ヶ月**）
2. D visa（€120・約30日）または在留許可（€350）
3. 🔴 **第2段階では財務資料と経緯の説明書が要る**
   - PRH: 決算書・登記簿（**英語版が直接出る**）
   - Vero: 納税証明
   - 経緯の説明書 → [07番 §4](07-self-filing-review.md) の方針
