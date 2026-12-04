# Startup Code 申請 — ピッチ本文（ドラフト）

作成: 2026-12-03 / 提出先: Startup Estonia（Startup Committee）
申請プラットフォーム: Dealum / 手数料: **無料** / 判定: **10営業日**
数値の出典: [00-business-evidence-pack.md](00-business-evidence-pack.md)（本番DB実測）

> ⚠️ **提出前に必ず読むこと**
> - 本文は英語で提出する。以下は**そのまま貼れる英語本文**＋日本語の注記
> - ✅ **数値は 2026-12-03 に再集計済み**（本番DB実測・REST API 経由）。
>   再集計スクリプト: `scratchpad/refresh_figures.py`
> - 🔴 **訂正2（12-04）**: 累計注文を 108,036 → **108,036** に修正。
>   差分 8,445件は**スウェーデンのパイロットに移行した過去データ**で実稼働ではない。
>   90日注文も 38,841 → **38,841**（SE 95件を除外）。EUR GMV は元から SEK を
>   含まないため **€1,105,330 のまま変わらない**。
> - 🔴 **訂正**: 当初「年換算 €4.4M」としたが**過大**だった。
>   直近90日 €1,105,330 × 4 = **約 €4.4M** が正。
>   €4.4M は11月単月 ×12 の run-rate で、**trailing 90日の年換算とは別物**。
>   申請書では **€4.4M（trailing）** を使う
> - 🔴 **フォームの実際の項目名・文字数制限に合わせて分割すること**。
>   以下は内容のドラフトであり、フォームの構造は申請時に確認する
> - 認定コードの有効期間は **8ヶ月**。取得したら期限を管理する

---

## 0. 審査基準と当社の充足状況

委員会は**地元スタートアップ・エコシステムの現役プレイヤー**で構成され、
以下を評価する。

| 審査基準 | 当社の状況 | 評価 |
|---|---|---|
| **Innovation**（市場に対する新規性） | 欧州4カ国のレジ規制を1基盤で満たす。
注文の26.3%が自己注文チャネル（キオスク+QR） | ◎ |
| **Scalability**（拡張性） | マルチテナント144組織・217店舗収容。
国追加がデータ駆動で線形コストにならない | ◎ |
| **Global market potential** | 7カ国の設定投入済み・EU4カ国で稼働 | ◎ |
| **Team capability** | 創業者が196万行を実装・4カ国の規制対応を完遂 | ◎ |
| **MVP readiness** | 🔴 **本番稼働中**。累計108,036件処理・直近90日 €1.10M | ◎◎ |

### 🔴 法的定義との関係（最重要）

外国人法の startup の定義:
> **エストニアに登録された会社が所有する事業単位**で、
> **operations を開始しようとしており**、革新的で反復可能なビジネスモデルを
> 開発・launch することを目的とし、**大きなグローバル成長可能性**を持つもの。
> **設立10年以内**。

**→ 2つの要件を満たす必要がある:**
1. **エストニア登録法人（OÜ）が事業単位を所有する**
   → ✅ **ただし Startup Committee の段階では OÜ 不要**（§1.5）。
   OÜ は**第2段階（在留許可）の前提条件**。**今週そのまま提出できる**
2. **設立10年以内** → Sciometa Oy は該当（本番最初の注文は 2025-07）

**既存の稼働企業でも対象**であることは確認済み
（「ビザは startup の設立と**既存の startup の発展**の両方に対して発給される」）。

🔴 **ただし「エストニアに住むこと」が前提**。
ビザ・許可は**エストニアでの滞在**のために発給され、
**国外から会社を運営するためのものではない**。ピッチでも移住意思を明記する。

### 却下の主な理由（回避すべき点）

- 事業計画書の準備不足
- 財務資料の不足 ← 🔴 **当社の唯一の弱点**（00番 §4.2）
- 不適切な会社構造
- **機能する製品がない** ← 当社は該当しない（本番稼働中）

---

## 1. 英語本文（コピーして使用）

### Company / Product Overview

```
Sciometa builds the operating system for independent restaurants in Europe.

One platform replaces what a restaurant currently buys from five different
vendors: point of sale, guest self-ordering, table reservations, staff
scheduling, and the restaurant's own website. Critically, the same platform
satisfies the cash-register and fiscal-receipt regulations of four different
countries — Finland, Estonia, Sweden and Germany — which is where every
competitor in this segment stops.

The platform is live and processing real money today. In the last 90 days it
handled 38,841 orders worth EUR 1,105,330 across 28 live restaurant locations in
Finland and Estonia, with a further pilot running in Sweden. Since launch it has
processed 108,036 orders on the platform.

This is not a prototype. It is production infrastructure that restaurants
depend on to take payment, print legally compliant receipts, and close their
books every night.
```

**日本語注記**: 冒頭で「本番稼働している」ことを宣言する。
却下理由の最大が「機能する製品がない」なので、**最初の3行で潰す**。

---

### The Problem

```
Independent restaurants in Europe face a problem that large chains do not.

Every country regulates cash registers differently. Sweden requires a
manufacturer declaration (tillverkardeklaration, SKV 1509) filed per software
version, plus signed control codes and X/Z daily reports. Germany requires a
certified TSE security module under KassenSichV and a 20-file DSFinV-K export
in a byte-exact format. Finland and Estonia have their own VAT and receipt
rules — Estonia has no reduced food VAT rate at all, which inverts how gift
vouchers must be taxed compared with Finland and Sweden.

The global vendors (Toast, Square, Lightspeed) do not implement these
small-market regulations well, and they do not speak the languages these
restaurants' customers speak. The local vendors cover one country each.

So an independent restaurant that operates in two countries — or simply wants
to open a second location across a border — has no single system that works.
It ends up with a different POS per country, plus separate contracts for
ordering, reservations, scheduling and its website. Five vendors, five bills,
no shared data.
```

**日本語注記**: 規制の具体名を出すのが効く。
**「実装した者しか書けない具体性」**が技術的な本物さの証明になる。

---

### The Solution

```
Sciometa is a single multi-tenant platform where the country is a data
attribute, not a code branch. An organisation carries a country and currency,
and country-specific defaults — VAT rates, rounding rules, receipt layout,
business-day boundary, fiscal signing — resolve from configuration tables.

This is why adding a country is not a rewrite. Seven countries are already
configured in production (FI, EE, SE, DE, IS, AU, NZ).

On top of that base, the platform covers the whole restaurant:

- POS for iOS, Android and desktop, with offline capability
- Guest self-ordering by QR code from the customer's own phone, in 15 languages
- Self-service kiosk and self-checkout stations
- Kitchen, service and customer-facing displays
- Table reservations with deposits and consent capture
- Gift cards, implemented against the actual VAT law of each country
- Shared-QR ordering for food halls: one printed code at a communal table serves
  every tenant in the venue, with per-tenant pickup and rotation of listing order
- Staff scheduling and time tracking, billed per seat
- Inventory with recipe-level consumption
- Automatic website generation for the restaurant
- A Raspberry Pi print relay so cheap network printers behave like certified
  fiscal printers
- Payments through Stripe, Nets, Viva, SumUp and Swish

Product tours are publicly available:
point of sale — https://www.youtube.com/watch?v=ufwXSbPpXGY
staff scheduling — https://www.youtube.com/watch?v=-7prs42Vsbg

The regulatory work is the moat. The German DSFinV-K exporter generates all
twenty CSV files in-house, tested byte-for-byte against a reference export,
with 140 automated tests green. The Swedish fiscal module generates its own
manufacturer declaration artefacts, and the first Swedish restaurant moves from
pilot to full deployment in January 2027. A new entrant needs roughly a year to
reach this point, and from 2027 the Swedish declaration becomes the SaaS
vendor's own legal obligation — which means only vendors capable of filing it
will be allowed to sell there at all.
```

**日本語注記**: 「国はデータ属性でコード分岐ではない」は
**スケーラビリティの技術的証明**なので必ず入れる。
2027年の SE 規制変更は**参入障壁が今後さらに上がる**という将来の話なので強い。

---

### Traction

```
All figures below are measured directly from the production database on
4 December 2026.

Scale
- Processed volume, trailing 90 days (EUR markets): EUR 1,105,330
  — an annualised run-rate of about EUR 4.4 million
- Last full month (Nov 2026): EUR 402,420 processed
- Active organisations: 13 companies with production volume (21 including pilots)
- Live locations: 28 (25 Finland, 3 Estonia); 1 further pilot in Sweden
- Orders processed on the platform since launch: 108,036
- Registered staff users: 432
- Products configured: 4,887

Growth — monthly GMV in EUR markets
- Sep 2025: EUR 44,873
- Mar 2026: EUR 185,957
- Jul 2026: EUR 296,574
- Nov 2026: EUR 402,420
That is 9.0x in fourteen months, close to monotonic.

Retention
Six organisations have been live for nine months or more and all six are still
transacting this month. The longest unbroken run is seventeen months. No
customer that reached production use has left. Restaurants do not switch
point-of-sale systems casually, and the switching cost works in our favour once
a kitchen is running on the platform.

Pace
The company was registered on 6 April 2025. Everything above — the platform,
four national fiscal regimes and this volume — was built in roughly twenty
months, by one developer, without outside investment.

Channel mix — evidence that the self-service products are real, not demos
Of 38,841 orders in the last 90 days:
- 72.7% through the POS (staff-operated)
- 19.3% through self-service kiosk / self-checkout
- 7.0% through guest QR ordering on the customer's own phone
So 26.3% of all orders are placed by the guest without staff involvement.

Estonia specifically
Estonia is already our second largest market by GMV. Fukuoka style OÜ, a
Tallinn-based Japanese restaurant group, runs three locations on the platform:

  Jaapani toit Yui Kalamaja   3,822 orders   EUR 167,919   avg EUR 43.93
  Izakaya Taro Vanalinn       2,615 orders   EUR  83,470   avg EUR 31.92
  Onigiri Taro Tallinn          416 orders   EUR   5,076   avg EUR 12.20

That is EUR 257,807 in 90 days from Estonian locations, live since
September 2026 and still running.
```

> 🔴 **スウェーデンの扱い（2026-12-04 確認）**
> Washoku TOMO は**試験導入中で、2027年1月から本格導入が決定**している。
> DB の 8,445件（2022-04〜2026-09）は**過去データの移行分**であり、
> `source` が全件 NULL・平均単価 約SEK 3,400（月次集計レベル）・
> プラットフォーム稼働前の2022年から始まる、という3点から**実稼働ではない**。
> → **稼働店舗数・継続率・GMV には含めない。**
> 「2027年1月に本格導入予定のパイロット」として別記する。

**日本語注記**: チャネル構成比（26.3%が客の自己注文）は
**「自己注文機能が本当に使われている」証明**として強い。
エストニアの実績は**「現地に既に顧客がある」**という他国では書けない材料。

---

### Food halls — the same platform sold once per venue instead of once per restaurant

```
The shared-QR food hall product is the clearest example of why this platform
scales differently from a per-restaurant POS.

At Train Factory (Konepaja, Helsinki), a food hall with more than twenty
restaurants and bars, the operator has
authorised a single shared QR code on the communal tables. One printed code lists
every participating tenant; the guest orders from any of them on their own phone,
pays up front, and is directed to the right counter for pickup.

Five tenants are live on it today — spanning Japanese, Mexican, Vietnamese,
Italian and pizza kitchens — and eleven more are configured and waiting. Two of
the five live tenants are independent operators with no prior relationship to us,
which is what makes the pilot a commercial result rather than an internal test.
The shape of the sale is different from selling a POS: one conversation with the
venue operator opens a route to every tenant inside it, at EUR 49 per tenant
per month.

The design decision that made it safe is worth stating, because it shows the kind
of problem this platform has already had to solve. Ordering in a food hall could
not use the pay-after flow the product uses at a restaurant's own tables. A food
hall code is printed and permanent, and the communal seats have no staff to issue
a PIN, so a pay-after flow would open a shared tab that anyone holding a photo of
the code could read and add to. Food hall ordering is therefore pay-before only:
no shared tab exists, an order is created only once it is paid, and a tenant that
cannot currently be charged is excluded rather than shown as orderable.

This matters for Estonia directly. Tallinn has food halls of the same kind, and
acquiring one venue brings in several tenants at once — a materially faster route
into a new market than signing restaurants one at a time.
```

**日本語注記**: 🔴 **これが Scalability の最強の材料。**
⚠️ **先行5社の実名は伏せる方針**（2026-12-03）。施設名 Train Factory は出す。
ジャンルだけ書けば「独立系に広がった」ことは伝わる。
「1店舗に1QR」ではなく「**1施設のQRが22テナントを束ねる**」構造は、
施設単位で売れることを意味する。
pay-before の設計判断（写真を持つだけで他人の伝票に相乗りできる問題を構造的に消した）は
**規制対応だけでなくセキュリティ設計もできる証拠**として効く。
エストニアにも同種のフードホールがあり、**施設1件で複数テナントが入る**ので
現地顧客ゼロから始めるより速い。

---

### Why Estonia

```
Estonia is not a fallback location for this business. It is already the
second largest market by transaction volume, and it is the only country from
which the existing customer base can be served without degrading it.

1. Existing customers and revenue
   Three locations in Tallinn are live on the platform today, generating
   EUR 257,807 of processed volume in the last 90 days. The Estonian entity
   will take over this business directly, so it is revenue-generating from
   its first month rather than a shell company.

2. Continuity for the Finnish customer base
   Twenty-five locations in Finland depend on this platform daily. Tallinn is
   two hours from Helsinki by ferry, which means those customers keep the
   same level of support. From any other country they would lose it, and the
   business would lose the asset that makes it worth building on.

3. A base for Baltic expansion
   Latvia and Lithuania are the natural next markets. Estonia has no cash
   register certification regime at all, so the platform can be deployed
   immediately, and the Baltic market is reachable from Tallinn.

4. Fit with the Estonian technology ecosystem
   This is a fintech-adjacent product — it moves money, signs fiscal
   receipts, and integrates five payment providers. Estonia's e-governance
   and fintech ecosystem is the right environment for it, and the e-Residency
   infrastructure makes cross-border company operation a solved problem here
   in a way it is not elsewhere.

5. Commitment to relocate
   I intend to live in Tallinn and run the development of this product from
   Estonia. The Estonian company will do real work — product development,
   sales and support for the Baltic market — not hold a registration.
```

**日本語注記**: 🔴 **5番の移住意思は必ず入れる**。
「ビザは滞在のためで、国外から会社を運営するためではない」と
明記されているため、**ここを書かないと却下理由になる**。

🔴 **フィンランドの経緯には触れない**。Startup Code の段階は
**事業の適格性のみ**を見る。在留許可申請（第2段階）で別途説明する。

---

### Scalability

```
The platform is built so that growth does not require proportional cost.

Technical
- Multi-tenant from the ground up: one deployment already carries 212 tenant
  organisations and 217 locations, including trials and pilots alongside the
  paying base.
- Country support is configuration, not code. Adding a country means adding
  VAT rates, rounding behaviour, receipt fields and fiscal rules to data
  tables. Seven countries are configured today.
- Serverless infrastructure (PostgreSQL plus edge functions), so per-location
  operating cost falls as locations are added.
- 15 languages already shipped on the guest-facing ordering surface.

Commercial
- Customers arrive by referral. The current base is concentrated in Japanese
  and other Asian restaurant networks, where operators know each other and
  recommend tools. Acquisition cost is close to zero in that network.
- The same network exists in every European city, which is a repeatable
  go-to-market rather than a one-off.
- Food halls compress acquisition further: one agreement with a venue operator
  exposes every tenant inside it. At Train Factory that is more than twenty
  tenants from a single conversation — five already live, eleven more configured.
- Revenue is not POS-only. Staff scheduling already bills separately, per seat
  beyond each plan's included allowance, so a location can expand its spend
  without a new product being sold to it.

The largest single opportunity is payments. Card and terminal transactions
account for about 78% of EUR volume flowing through the platform — roughly
EUR 858,000 in the last 90 days — but each restaurant holds its own acquirer
contract, visible in the fifteen different payment-type labels in the data.
Sciometa currently earns a take rate of about 0.6% on the volume it processes.
Comparable platforms (Toast, Square) earn nearer 3% by owning the payment leg.
On existing volume alone, closing that gap is worth over EUR 100,000 of
additional annual recurring revenue — and 86% of that card volume sits with
just six organisations, so it is six commercial conversations rather than a
market campaign.
```

**日本語注記**: テイクレート 0.6% → 3% の余地は
**「今の売上が小さいこと」を強みに変換する**論点。
「6商談で取れる」という具体性が効く。

---

### Team

```
I am the founder and sole developer of the platform to date.

I wrote the production system: approximately 593,000 lines of TypeScript for
the backend, API and management dashboard, and approximately 1,369,000 lines
of Dart across the Flutter applications — POS, guest ordering, kiosk, kitchen
and customer displays.

More relevant than the volume is what it required: implementing the fiscal
and cash-register law of four countries correctly enough that real
restaurants pass real audits. That meant reading the primary legislation —
Swedish SKVFS regulations, German KassenSichV and DSFinV-K specifications,
the Estonian VAT Act on single-purpose vouchers — and building to it, rather
than delegating to a certification vendor.

Hiring plan in Estonia: the first roles are a developer and a
customer-success person for the Baltic market, as the Estonian entity's
revenue supports them.

In development: a separate read-only portal that lets a restaurant's external
accountant pull reports across the locations they are authorised for, so
month-end does not depend on the operator exporting files by hand. The
authentication and multi-organisation access layer is built; the reporting views
and export are still being implemented.
```

**日本語注記**: 行数だけでなく**「4カ国の法令を一次資料から読んで実装した」**
ことを書く。これが Team capability の実質的な証明になる。

---

### Business Model

```
Subscription per location, plus payment processing revenue.

Current subscription tiers (net of VAT): Basic EUR 29, Standard EUR 90,
Premium EUR 149 per location per month. Staff scheduling bills on top at
EUR 3.99 per seat beyond the allowance included with each plan, and food hall
tenants are priced separately at EUR 49 per tenant per month. Contracted
recurring revenue is approximately EUR 2,055 per month across the active base.

That number is deliberately small relative to the roughly EUR 4.4 million of
annualised volume the platform processes. The subscription has been priced to win the
installation; the revenue expansion is in the payment leg, as described under
Scalability.
```

**日本語注記**: 🔴 **MRR €2,055 を隠さない。** 隠すと財務資料との矛盾が出る。
**「意図的に安く入れて決済で回収する」**という戦略として説明すれば弱点が論点に変わる。

---

## 1.5 ✅ 今週提出できる — OÜ は不要（公式FAQで確認）

**Startup Estonia の公式FAQ:**
> **エストニア法人を持つことは startup visa の申請に必須ではないが、
> スタートアップ起業家向けの一時許可（temporary permit）の申請には前提条件である。**

**→ Startup Committee への申請は OÜ なしで今週提出できる。**
OÜ が必要になるのは**第2段階（在留許可）**。

### 正しい順序

```
1. Startup Committee に申請        ← 今週。OÜ 不要・無料・10営業日
2. 認定コード受領（有効8ヶ月）
3. D visa 申請（€120）            ← これで入国・滞在できる
4. OÜ をエストニアで設立            ← このタイミング
5. 一時在留許可（TRP）申請（€350）  ← OÜ と自分の持分が必要
```

🔴 **OÜ の設立を待つ必要はない。順序を逆にすると時間を無駄にする。**

### 既に法人がある場合の扱い（公式FAQ）

> **自国の商業登記簿に既に登記されている場合、
> Startup Committee の申請フォームでその登記情報を記入するよう求められる。**

**→ フォームに Sciometa Oy の登記情報（Y-tunnus / kaupparekisteri）を記入する欄がある。**
これは有利な材料。実績のある既存法人として申請できる。

### 申請URL（公式サイト記載）

```
https://app.dealum.com/#/company/application/new/22/fbscrckdd1hmjejisjgw3x73wbfbcz58
```

🔴 **URL は変わる可能性があるため、必ず [startupestonia.ee/startup-visa/](https://startupestonia.ee/startup-visa/)
から辿って最新のリンクを使うこと。**

問い合わせ先: `database@startupestonia.ee`

### 申請の性格

> **投資家へのピッチ、またはアクセラレータへの応募に近い。詳細かつ説得的に。**
> **ピッチデッキと財務計画が主要な構成要素。**

→ §3 の添付資料を用意する価値がある。

---

## 2. 提出前チェックリスト

- [ ] 🔴 **数値を提出直前に再集計**（00番 §9 の注意点に従う）
      — `test` / `sciometa` を含む組織を除外 / EUR と SEK を合算しない /
      金額列は `orders.total`
- [ ] フォームの実際の項目名・文字数制限を確認して分割
- [x] ~~OÜ の設立が前提条件か~~ → ✅ **不要**（公式FAQ・§1.5）。
      OÜ は第2段階（在留許可）で必要。**今週そのまま提出できる**
- [ ] フォームの「既存法人の登記情報」欄に **Sciometa Oy の登記情報**を記入
      （Y-tunnus / kaupparekisteriote）
- [ ] 移住意思（Why Estonia の5番）が入っているか
- [ ] フィンランドの経緯に**触れていない**か（第2段階で扱う）
- [ ] 製品のデモ環境 / スクリーンショット / 動画のリンクを用意
- [ ] 認定コード取得後、**有効期間8ヶ月**の期限を管理

## 3. 添付・補強資料

**✅ 4点とも完成済み。今週そのまま提出できる。**

| # | 資料 | 内容 |
|---|---|---|
| 1 | **Traction Record**（Artifact） | 成長曲線17ヶ月・国別実績・継続率・チャネル構成・規制マトリクス |
| 2 | **Technical Annex**（Artifact） | 国別解決パスの図解・7カ国の設定一覧・マルチテナント構造 |
| 3 | **スクリーンショット3枚** | `ReactRestaurantPOS/public/user-manual/application/` |
| 4 | ★ **実店舗の稼働動画 31秒** | Tokyo Street のキオスク〜厨房〜受け取り。**実注文が映っている** |
| 5 | **製品ツアー動画2本（YouTube）** | ✅ 公開確認済み。[SciPOS](https://www.youtube.com/watch?v=ufwXSbPpXGY) / [Shift App](https://www.youtube.com/watch?v=-7prs42Vsbg) |

**4 が最も強い。** Instagram で公開済みの通常の事業発信であり、
申請用に作った資料ではない点が信憑性を高める。
**英語の注釈文は [09番 §2](09-attachment-capture-guide.md) に用意済み**
（動画の再編集は不要・提出時に添えるだけ）。

詳細と提出前チェックは [09番](09-attachment-capture-guide.md)。

### 旧リスト（09番に移行済み）

### ✅ 作成済み（2026-12-03）

| 資料 | URL | 用途 |
|---|---|---|
| **Traction Record** | https://claude.ai/code/artifact/404cf7c0-bfdd-46f2-9741-254de2a04be4 | 成長曲線・国別実績・継続率・チャネル構成。**Traction の裏付け** |
| **Country As Configuration**（技術附属文書） | https://claude.ai/code/artifact/bd8d2804-6d27-4ae8-b88b-64fa43fe4ee8 | 国別対応がデータ駆動であることの図解。**Scalability の裏付け** |

いずれも**非公開**。Dealum に URL を貼るか、共有メニューから公開して使う。
ライト/ダーク両テーマ対応・スマホ可。

🔴 **提出前に数値の鮮度を確認する**（注文は毎日増える）。
更新する場合は同じファイルパスで再 publish すれば URL は変わらない。

### 2つの資料の役割分担

- **Traction Record** → 「本当に動いていて成長しているか」
  （却下理由の最大「機能する製品がない」を潰す）
- **Country As Configuration** → 「なぜスケールするのか」
  （審査基準の Scalability と Innovation に直接対応）

図は**比較**になっている: 左が「国ごとにコードを分岐する従来型」、
右が「設定から解決する当社」。**5カ国目のコストの差**が一目で分かる形にした。

### 🔴 スクリーンショットは自分で撮る必要がある

`ReactRestaurantPOS/scripts/guides/` に Playwright の自動撮影がある
（メモリ: guide-screenshot-automation）。**本番ではなくデモデータで撮る**仕組み。

```bash
npm run dev                                    # 別ターミナル
npm run guides:seed  -- --email setup+se-test@sciometa.com
npm run guides:shots -- --email ... --password '...'
npm run guides:shots -- --only tos-guest-menu  # 個別撮影
```

- 対象アプリは `pos` / `accountant` / `shift` の3つ
- 撮影対象の定義は `shots.config.ts`
- ⚠️ **デモデータは SE (kr) 建て**なので、EE 向けに見せるなら通貨に注意
- `tos-guest-menu`（客側メニュー・幅420px）は既に定義済み

**これは dev サーバーと認証情報が必要なので、実行はご自身で。**
撮れた画像を Dealum に添付するか、上記2つの資料に埋め込める。

### 残りの候補（任意）

- [ ] 成長曲線のグラフ（00番 §2 の月次表を図に）
- [ ] 本番ダッシュボードのスクリーンショット
- [ ] 顧客店舗での稼働写真・動画（許可を取る）
- [ ] 技術アーキテクチャ図（マルチテナント・国別設定の構造）
- [ ] DE TSE / SE Kassaregister のテスト結果（140件 green）

## 🔒 顧客名・施設名の開示方針（2026-12-03 確定）

| 対象 | 開示 | 書き方 |
|---|---|---|
| **Fukuoka style OÜ（EE 3店舗）** | ✅ **実名可** | 店舗名も実名（Jaapani toit Yui Kalamaja /
Izakaya Taro Vanalinn / Onigiri Taro Tallinn）。**エストニア実績の核なので実名で出す** |
| **Train Factory（施設名）** | ✅ **実名可** | 「Train Factory (Konepaja, Helsinki)」 |
| **フードコート先行5社** | ❌ **伏せる** | **ジャンルのみ**（Japanese / Mexican /
Vietnamese / Italian / pizza）。「5社のうち2社は当社と取引のなかった独立系」と書けば
**実証が内輪から広がった**ことは伝わる |
| **FI の既存顧客6社** | ❌ **伏せる** | 継続率の表は**プロフィール表記**
（"Japanese group, 2 locations" 等）。許可を得ていないため |

🔴 **資料ではテナント数を断定しない**（入れ替わるため）。
施設は Market Hall 掲載21店だが、公称は「yli 20 ravintolaa」なので
**"more than twenty restaurants and bars"** と書く。

---

## 4. 次の段階（認定後）

1. 認定書＋固有の application code を受領（**有効8ヶ月**）
2. PPA または大使館で予約
3. D visa（€120・30日）または在留許可（€350 / 大使館€380・最大2ヶ月）
4. 🔴 **この段階でフィンランドの経緯の説明書が必要**（07番 §4 の方針）

---

## 出典

- [Startup Visa — Startup Estonia（公式）](https://startupestonia.ee/startup-visa/)
- [Frequently asked questions — Startup Estonia（公式）](https://startupestonia.ee/frequently-asked-questions/)
- [Estonia Startup Visa Requirements (2026)](https://www.startupvisa.ee/estonia-startup-visa-requirements-2026/)
- [Estonia Startup Visa: Rules, Cost, Timeline, Rejections](https://eestifirma.ee/en/estonia-startup-visa/)
- [Your guide to navigating Estonia's startup visa — Work in Estonia](https://workinestonia.com/your-guide-to-navigating-estonias-startup-visa-a-step-by-step-process-for-aspiring-entrepreneurs/)
- [The Estonia Startup Visa explained — Remote Work Europe](https://remoteworkeurope.eu/insights/estonia-startup-visa-explained/)
