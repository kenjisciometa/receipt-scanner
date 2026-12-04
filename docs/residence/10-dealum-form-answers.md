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

---

## 1. One-liner（1文）

> 🔴 **フォームの指示**: 「**マーケティング文ではなく説明的な文**にすること」。
> 公式の型: `(Company name) is developing (a defined offering) to help
> (a defined audience) (solve a problem) with (secret sauce)`
> → 優位性の主張（"no competitor does this" 等）は**ここに書かない**。
> Solution と Market の欄で書く。

**推奨（型に厳密に沿った版）**

```
Sciometa is developing an all-in-one restaurant platform to help independent
restaurants in Europe run ordering, payment and legally compliant receipts
across multiple countries, by resolving each country's cash-register and VAT
rules from configuration rather than separate country-specific software.
```

| 型の要素 | 該当部分 |
|---|---|
| Company name | Sciometa |
| a defined offering | an all-in-one restaurant platform |
| a defined audience | independent restaurants in Europe |
| solve a problem | 多国間で注文・決済・法令準拠レシートを運用する |
| **secret sauce** | **国ごとの規制を設定から解決する**（国別ソフトを分けない） |

**短い版**（文字数制限が厳しい場合）

```
Sciometa is developing an all-in-one restaurant platform to help independent
European restaurants handle ordering, payment and country-specific
cash-register compliance from a single system.
```

---

## 2. Problem（1〜3文）

```
Every European country regulates cash registers differently — Sweden
requires a per-version manufacturer declaration and signed control codes,
Germany a certified TSE module and a 20-file DSFinV-K export, and Estonia
taxes gift vouchers the opposite way to Finland because it has no reduced
food VAT rate. The global vendors do not implement these small-market rules
and do not speak the languages these restaurants' customers speak, while
local vendors cover one country each. An independent restaurant that crosses
a border therefore needs a different POS per country, plus separate
contracts for ordering, reservations, scheduling and its website.
```

---

## 3. Solution（1〜3文）

```
Sciometa is a single multi-tenant platform where country is a data attribute
rather than a code branch: VAT rates, rounding, receipt layout, business-day
boundary and fiscal signing all resolve from configuration, so seven
countries are already configured in production. On top of that base it
covers the whole restaurant — POS, guest QR ordering in 15 languages,
self-service kiosks, kitchen displays, reservations, gift cards, scheduling,
inventory and payments through five providers. The regulatory layer is the
moat: the German DSFinV-K exporter generates all twenty CSV files in-house,
byte-tested against a reference export, with 140 automated tests green.
```

---

## 4. Traction（最重要・数字で）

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

## 5. Business model / Financials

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

## 6. Market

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

## 7. Why Estonia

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
Baltic market — not hold a registration.
```

---

## 8. Team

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

## 9. Accomplishments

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

## 10. Media / 添付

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

## 11. 既存法人の登記情報 ✅ 確認済み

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

## 12. 提出前チェックリスト

- [ ] 🔴 **数値を再集計**（§4 と §5。注文は毎日増える）
- [x] Y-tunnus と設立日 — ✅ **3521767-2 / 2025-04-06**（§11）
- [x] 英語版の登記簿 — ✅ **PRH 発行の英訳付き抄本が手元にある**（再取得不要）
- [ ] フォームの実際の項目名を確認し、無い項目は飛ばす
- [ ] 文字数制限のある項目は「短い版」に差し替え
- [x] 顧客名の実名掲載 — ✅ 許可取得済み
- [x] 動画の添付許可（Tokyo Street） — ✅ **許可取得済み（2026-12-04）**
- [x] 動画のファイル名変更 — ✅ `sciometa-kiosk-tokyo-street.mp4`
- [x] YouTube 2本の公開設定 — ✅ 公開確認済み
- [ ] 🔴 **フィンランドの経緯には触れない**（Startup Code は事業の適格性のみ。
      経緯は第2段階の在留許可申請で説明する）

---

## 13. 提出後

1. 認定書＋固有の application code を受領（**有効8ヶ月**）
2. D visa（€120・約30日）または在留許可（€350）
3. 🔴 **第2段階では財務資料と経緯の説明書が要る**
   - PRH: 決算書・登記簿（**英語版が直接出る**）
   - Vero: 納税証明
   - 経緯の説明書 → [07番 §4](07-self-filing-review.md) の方針
