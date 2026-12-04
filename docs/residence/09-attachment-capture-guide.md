# 添付資料 — 撮影・取得ガイド

作成: 2026-12-03
用途: EE Startup Code 申請（[08番](08-startup-code-pitch.md)）の添付資料
完成済みの添付: 下記 §0

> この文書は**自分の手で撮る/集める必要があるもの**の手順書。
> 既存の Playwright 自動撮影パイプラインを流用するので**手撮りしない**。

---

## 0. 添付資料の完成状況

| # | 資料 | 状態 | 所在 |
|---|---|---|---|
| 1 | **実績1枚もの**（成長・継続・チャネル・規制） | ✅ **完成** | Artifact（Traction Record） |
| 2 | **技術アーキテクチャ**（国別解決・マルチテナント） | ✅ **完成** | Artifact（How Sciometa Adds a Country） |
| 3 | ダッシュボードのスクショ | ✅ **完成（3枚）** | `public/user-manual/application/` |
| 4 | **実店舗の稼働動画（31秒）** | ✅ **完成・既存素材** | 本章 §2（Instagram 公開済み） |
| 5 | 製品ツアー動画 2本 | ✅ **公開確認済み** | 本章 §3（YouTube・SciPOS と Shift App） |
| 6 | 店舗写真（静止画） | ❌ **不要** | 4 が完全に代替 |

**1〜5すべて提出可能な状態。6 は不要。** 残る未着手は公的書類（§4）のみ。

---

## 1. 本番ダッシュボードのスクリーンショット

### ✅ 2026-12-04: 申請用の撮影は実装・実行済み

**3枚を撮影し、内容を目視確認済み。**

| 出力 | 内容 |
|---|---|
| `public/user-manual/application/products.png` | **60商品・22カテゴリ**・EUR 表記・SKU とカテゴリ付き |
| `public/user-manual/application/order-history.png` | 注文一覧（Split Bill / Refunded / 複数店舗 / Cash・Credit Card） |
| `public/user-manual/application/reports.png` | **16注文・€292.80・VAT €34.83**・2店舗の日次推移グラフ |

#### 実装した内容（再現可能）

- `shots.config.ts` に **`application` app** を追加
  （`GUIDE_SHOTS_APPLICATION_EMAIL/_PASSWORD` を参照）
- 撮影用の shot を3つ定義: `app-products` / `app-order-history` / `app-reports`
- 実行: `npm run guides:shots -- --only app-products`（他2つも同様）

```bash
npm run dev                                      # 別ターミナル
npm run guides:shots -- --only app-products
npm run guides:shots -- --only app-order-history
npm run guides:shots -- --only app-reports
```

#### 🔴 解決した2つの落とし穴（再発させないこと）

**① 既定の `pos` アカウントは SE テスト組織**
`GUIDE_SHOTS_EMAIL` は `setup+se-test@sciometa.com`（SE Test Restaurang・
SEK・商品15点）で、画面に **`CCA Error 1` / `996,99 kr`** が写る。
申請用には使えない。→ **`app: 'application'` を指定すること**。

**② 固定待ち時間だと読み込み中を撮ってしまう**
既存の help shot は `waitForTimeout(2500)` のみなので、
Reports と Order History は**スケルトン表示のまま撮れてしまう**。
マニュアル用途では許容だが、申請では**逆効果**。
→ 申請用 shot は**金額の正規表現が画面に現れるまで待つ**実装にした。

**③ 既定の日付範囲が「Today」で1件しか出ない**
Reports も Order History も既定が当日なので、
**1注文・€26.00** という「ほぼ停止した事業」の絵になる。
→ 撮影前に**日付範囲を This Month / Last 7 Days に切り替える**実装にした。

#### デモデータの整理（2026-12-04 実施）

撮影対象の `Restraunt group`（`demo@sciometa.com`）から**32件を非表示**にした。

| 分類 | 件数 | 理由 |
|---|---|---|
| **実店舗から取り込んだメニュー** | 7 | 🔴 顧客データの外部流出を防ぐ |
| テスト用文字列 | 21 | `AI Test*` / `test*` / `Sciometa` / `suiii` 等 |
| 不自然な価格 | 4 | `Margherita Pizza €0.00` / `Pancake €0.01` 等 |

→ active 62件が残り、一般的なレストランメニューとして見える状態になった。
**復元用SQL: [restore-demo-products.sql](restore-demo-products.sql)**（ID を明記）。
🔴 実店舗メニュー7件は**恒久的に inactive のままが望ましい**。

---

### 参考: 既存の自動撮影（マニュアル用）

`ReactRestaurantPOS/scripts/guides/` に **Playwright ベースの自動撮影**がある。
実画面にログインして操作し撮影する仕組みで、既に **40枚以上の shot が定義済み**。

| ファイル | 役割 |
|---|---|
| `shots.config.ts` | **撮影対象の定義。編集するのはここだけ** |
| `capture-screenshots.ts` | Playwright 実行本体。触らない |
| `seed-demo-data.ts` | 撮影用デモデータの投入/削除 |

正典: `scripts/guides/README.md`
使い方（日本語）: `docs/claude/operations/help-guide-screenshot-workflow.md`

### 実行手順

```bash
cd ReactRestaurantPOS
npm run dev                                    # 別ターミナルで起動

# 撮影用デモデータを投入
npm run guides:seed  -- --email setup+se-test@sciometa.com

# 撮影（.env.local に GUIDE_SHOTS_EMAIL/_PASSWORD/_BASE_URL があれば省略可）
npm run guides:shots -- --email ... --password '...'

# 特定の shot だけ撮り直す
npm run guides:shots -- --only help-reports

# 撮影せず整合性チェックのみ
npm run guides:check
```

### 申請に使う shot（既に定義済み）

ビザ申請で「機能する製品がある」ことを示すのに適したもの。

| shot id | 示せること |
|---|---|
| `help-reports` | 売上レポート — **事業が実際に金額を扱っている** |
| `help-order-history` | 注文履歴 — 取引量の実在 |
| `help-products` | 商品管理 — 運用されているマスタ |
| **`tos-guest-menu`** | **客のスマホ注文画面**（幅420pxで撮影済み） |
| `tos-qr-codes` | QR発行画面 |
| `kiosk-displays` | キオスク/ディスプレイ設定 |
| `giftcard-dashboard` | ギフトカード |
| `help-shift-schedule` | シフト管理 — プラットフォームの広さ |
| `reservations-public-page` | 予約の公開ページ |

既存ファイルは `public/user-manual/guides/<guide-slug>/` に出る。

### 🔴 注意点（メモリに記録済みの落とし穴）

- **デモデータは SE（kr 表記）** で投入される。
  申請資料で通貨を揃えたいなら、撮影後に通貨表記を確認する
- `tos-guest-menu` は客用URLのトークンが DOM に無いため
  **「Copy URL」をクリックしてクリップボードを読み戻す**実装。
  取得できないと**明示的に失敗する**（静かに壊れない）
- 対象アプリは3つ（`pos` / `accountant` / `shift`）。`app` フィールドで切替
- フードコート共通QRのハブ画面は**未対応**

### 🔴 顧客データを出さない

撮影は**デモデータで行う**。本番の顧客データが写ったスクショを
外部に提出しないこと（顧客固有データを共有資料に焼かない原則）。
`guides:seed` のデモ組織を使えば自動的に満たせる。

---

## 2. ✅ 実店舗の稼働動画（最有力の添付資料）

**ファイル**: `AQMDH6CJtn3enUp4Qf2Zjqz_FK11504DTk9SQ-OX_f2rkaTWwUnv9h6U8awts56PqZWNF8XceLxOQJSsQTxwBLKhCwjJ1U2C9Dt7y1Q.mp4`
（現在 `~/Downloads/`。提出前に分かりやすい名前へ変更すること）

| 項目 | 値 |
|---|---|
| 長さ | **31.7秒** |
| 解像度 | 720×1280（**縦型**） |
| サイズ | 5.9 MB |
| 音声・字幕 | フィンランド語字幕 |
| 公開状況 | **Instagram で公開済み** |
| 撮影場所 | **Tokyo Street**（FI の実顧客・17ヶ月継続） |

### なぜこれが最も強い添付資料か

**実際の注文が画面に流れている**ため、デモではないことが映像で証明される。
当初「必要」としていた店舗写真5種のうち**4種をこの1本がカバー**する。

| 当初必要とした被写体 | この動画 |
|---|---|
| キオスク端末が店頭にある様子 | ✅ 3台 |
| 客が自己注文する場面 | ✅ キオスク操作 + 決済端末 €19.70 |
| 厨房ディスプレイ（KDS/SDS） | ✅ **実注文 #0023 salmon ramen が PENDING 表示** |
| 実店舗での稼働 | ✅ Tokyo Street 本番店舗 |
| レシート・プリンタ | ❌ 映っていない（重要度は低い） |

さらに **Instagram で既に公開していた通常の事業発信**であり、
ビザ申請用に作った資料ではない点が信憑性を高める。

### 🔴 提出前の確認

- [ ] **Tokyo Street に申請書類への添付許可を取る**
      Instagram 公開済みでも**用途が異なる**ため一言確認する。
      17ヶ月継続の顧客なので話は通しやすい
- [ ] ファイル名を変更（例: `sciometa-kiosk-tokyo-street.mp4`）
- [ ] 字幕がフィンランド語のままなので、**下記の英語注釈を添える**

### 英語の注釈文（提出時にそのまま添付）

```
Self-service kiosk in production — Tokyo Street, Helsinki (31 seconds)

Originally published on our Instagram account as part of ordinary customer
communication, not produced for this application. On-screen captions are in
Finnish; the timestamps below describe what is shown.

  0:02  Tokyo Street, a Helsinki restaurant that has run on the platform for
        seventeen consecutive months. Three Sciometa self-service kiosks are
        installed on the floor.

  0:08  A guest places an order at the kiosk. This is the channel that
        accounts for 19.4% of all orders processed on the platform.

  0:11  Payment is taken at the integrated card terminal — EUR 19.70 on this
        order. Sciometa drives the terminal directly; the restaurant does not
        operate a separate payment device.

  0:15  The order reaches the kitchen in real time. The Service Display System
        shows order #0023, one salmon ramen, status PENDING. This is a live
        order being prepared, not a mock-up.

  0:22  The guest collects the dish at the counter.

  0:26  Kitchen staff mark the order complete and the queue returns to
        "No active orders".

  0:29  Closing card: "TOKYO STREET powered by SciPOS".

What this demonstrates: the full order lifecycle — self-service ordering,
card payment, kitchen routing, fulfilment and completion — running
unattended in a real restaurant during service.
```

**→ この注釈は動画を再編集せずに済む。** 提出フォームの説明欄か、
添付の README として同梱する。

---

## 3. 製品ツアー動画 / デモ環境

### ✅ 既存の YouTube 動画 2本（公開確認済み・2026-12-04）

**誰でも視聴できる状態。そのままリンクを添付できる。**

| 製品 | URL |
|---|---|
| **SciPOS**（POS クイックスタート） | https://www.youtube.com/watch?v=ufwXSbPpXGY |
| **Shift App**（シフト管理） | https://www.youtube.com/watch?v=-7prs42Vsbg |

ヘルプページの `QUICK_START_VIDEOS`（`src/app/[locale]/help/page.tsx`）に
定義されている**実在する唯一の2本**。

**位置づけ**: これは「製品の使い方」を示すツアー。
**「実店舗で稼働している」訴求は §2 の動画が担う**ので、役割を分けて添付する。

**Shift App の動画には固有の価値がある**: ピッチ本文で
「POSだけでなくシフト管理まで含む統合プラットフォーム」と主張しているが、
その裏付けがスクリーンショットに無い（撮影時に shift アプリが未起動だった）。
**この動画がその穴を埋める。**

### 英語の添え書き（提出時に添付）

```
Product tour videos (publicly available on YouTube)

  SciPOS — point of sale
  https://www.youtube.com/watch?v=ufwXSbPpXGY

  Shift App — staff scheduling and time tracking
  https://www.youtube.com/watch?v=-7prs42Vsbg

These are the onboarding videos we publish for customers. They show the
product being operated; for the platform running in a live restaurant during
service, see the 31-second kiosk video.
```

### デモ環境のURLは出さない

🔴 **TOS のデモリンクは `?demo=` パラメータが正**。
誤ると本番の注文フローに入る恐れがあるため、**動画で代替する**のが安全。
§2 と上記2本で「機能する製品がある」証明は十分に足りる。

---

## 4. 提出パッケージの構成（確定）

Dealum のフォームに添付する想定。

```
1. Traction Record            … Artifact URL（実績の1枚もの）
2. Technical Annex            … Artifact URL（アーキテクチャ）
3. screenshots/               … 3枚（§1・application/*.png）
4. kiosk-tokyo-street.mp4     … 31秒・実店舗の稼働（§2）★最有力
   + 英語注釈（§2 の囲み）
5. YouTube 2本                … 製品ツアー（§3・公開確認済み）
6. 決算書・登記簿・納税証明     … 🔴 PRH / Vero から取得（未着手）
```

### 🔴 6 が唯一の未着手項目

却下理由の第2位が「**財務資料の不足**」であり、**当社の唯一の弱点**
（DBの数字は財務の正典ではない → 00番 §4.2）。

**ただし会計士は不要**と判明している（2026-12-04）:

| 書類 | 取得元 | 備考 |
|---|---|---|
| 決算書（tilinpäätös） | **PRH** | 提出義務があるので既にある。**英語の証明付きで出せる** |
| 商業登記簿謄本 | **PRH** | **英語版が直接発行される**（宣誓翻訳も不要） |
| 納税証明（verovelkatodistus） | **Vero / OmaVero** | |
| 銀行入金明細12ヶ月 | ネットバンク | 自分でエクスポート |
| 残高証明 | 銀行 | 生活費要件に使う |

**→ 2ヶ月待つ必要はなく、PRH から取り寄せれば数日。**

---

## 5. 作業順序

```
今日〜今週
  ├─ 🔴 PRH から決算書・登記簿（英語版）を取り寄せ   … 数日
  ├─ 🔴 Vero から納税証明
  ├─ Tokyo Street に動画の添付許可を取る（§2）
  └─ Startup Code 申請を提出 … 1〜4 で出せる

提出後〜認定待ち（10営業日）
  └─ 第2段階（在留許可）の書類を揃える
     無犯罪証明・アポスティーユ・健康保険・住居
```

🔴 **公的書類を待って提出を遅らせない。**
Startup Committee の審査は**事業の適格性のみ**を見るので、
1〜4 が揃っていれば今週出せる。財務資料が要るのは**第2段階**。
