# E-Rechnung Studio

**XRechnung と請求書 PDF をブラウザ内で作成。**

[English](../README.md) | [中文](README_zh.md) | [Deutsch](README_de.md) | [Español](README_es.md) | 日本語 | [Français](README_fr.md)

E-Rechnung Studio は、ブラウザ内で直接請求書を作成する Chrome / Edge 拡張機能（Manifest V3）です。構造化された **XRechnung 3.0（UBL 2.1、EN 16931）** XML と読みやすい **A4 PDF** を生成します。会社情報、顧客、請求書、生成ファイルは端末内に保存され、アカウントもアップロードもテレメトリもありません。

## できること

- **会社情報と銀行口座** — 発行者、担当者、税番号 / VAT ID、IBAN/BIC、支払条件、請求書番号の形式。
- **顧客管理** — 顧客の作成・編集・検索。発行時に顧客情報をスナップショットとして請求書へ取り込みます。顧客ごとに請求履歴と未収金額を表示します。
- **サービスプリセット** — よく使う明細行を一度保存し、エディターからワンクリックで挿入できます。
- **請求書エディター**：A4 ライブプレビュー、実際の PDF プレビュー、ライブ合計計算。
  - 説明、数量（小数対応）、単位、単価、税率（19 % / 7 % / 0 %）を入力する明細行。
  - サービス提供日または期間、支払期限、注文参照、買い手参照 / Leitweg-ID。
  - **小規模事業者規則（§ 19 UStG）**：0 %、税区分 E、自動注記、法定上限確認用の前年売上の任意入力。
  - **リバースチャージ（EU B2B / § 13b UStG）**：0 %、税区分 AE と `VATEX-EU-AE`、双方の VAT ID を検証。
  - **訂正請求書（Storno）** — 種類 381、負の数量と金額、元の請求書への参照、独自の注記。元の請求書は変更されず「取消済み」として表示されます。Storno は無料枠を消費しません。
- **発行してダウンロード** — 請求書番号を割り当て（使用済み番号をスキップし、手動番号の後はカウンターを進める）、`<番号>_Rechnung_<顧客>.xml` と `.pdf` を生成し、両方を端末内に変更不可の状態で保存します。
- **PDF の GiroCode** — SEPA 支払い用 QR コード（EPC069-12）を金額・摘要付きで埋め込み、銀行アプリで読み取れます。
- **支払い催促** — 未払い請求書向けに、請求書参照、残額、7 日後の新しい期限、銀行情報、GiroCode を記載した 1 ページ PDF を生成します。
- **発行前チェック** — 必須項目（§ 14 UStG / XRechnung）、日付の整合性、番号の重複、IBAN チェックサム、ドイツ VAT ID の形式とチェックディジット（ISO 7064 MOD 11,10）、合計と端数処理。
- **請求書一覧** — 検索、フィルター（未払い / 期限超過 / 支払済み / 発行済み / 下書き）、支払済み状態、期限超過の強調表示、年間概要（正味・総額・未収・期限超過額、§ 19 上限の進捗、前年売上を入力した場合はその比較）。下書きは編集・削除可能、発行済みは変更不可で、新しい下書きとしてコピーまたは Storno できます。
- **年次アーカイブとエクスポート** — 年ごとの ZIP（XML、PDF、CSV 概要）、税理士向けの全請求書 CSV エクスポート（21 列、UTF-8 BOM 付き）、XML と PDF を含む完全な JSON バックアップ / 復元（30 日間バックアップがない場合は通知）。
- **6 言語の UI** — ドイツ語、英語、スペイン語、フランス語、日本語、中国語。請求書ドキュメント（PDF と XML）は法令上の文言に合わせてドイツ語のままです。

## プライバシーと権限

| 権限 | 用途 |
|---|---|
| `storage` | 会社情報、顧客、番号カウンター、設定、ライセンス状態をローカル保存 |
| `unlimitedStorage` | より大きなローカル請求書データと会社ロゴの保存 |
| `downloads` | XML、PDF、催促書、CSV、ZIP アーカイブ、JSON バックアップのダウンロード |
| `https://api.annmax1983.com/*` | ライセンスの有効化と検証のみ |

- コンテンツスクリプトなし、閲覧ページへのアクセスなし、`tabs` / `scripting` 権限なし。
- 分析なし、テレメトリなし、アカウントなし。無料機能はネットワーク要求を一切行いません。
- リモートコードなし：全スクリプトと `pdf-lib` はパッケージに同梱（CSP `script-src 'self'`）。

## Free と Pro

- **Free** — 暦月 3 件まで発行可能（Europe/Berlin）。エディター、XRechnung XML と PDF、GiroCode、Storno、支払い催促、CSV エクスポート、年次アーカイブ、バックアップの主要機能はすべて含まれます。下書きは無制限で、訂正請求書は枠を消費しません。
- **Pro** — 請求書は無制限、請求書と PDF に会社ロゴを表示。買い切りライセンスでサブスクリプションはありません。

ライセンス確認は最大 2 時間に 1 回です。ライセンスキーがなければネットワーク要求は一切行いません。サーバーに接続できない場合も、期限内のキャッシュ済みライセンスで動作を続けます。

## ビルド

```bash
npm install
npm test                  # node --test tests/*.test.mjs — 75 テスト
npm run locales           # scripts/locales-data.mjs から _locales/<lang>/messages.json を再生成
npm run locales:check     # 6 言語を検証（キー、プレースホルダー、長さ）
npm run icons             # icons/icon{16,32,48,128,220}.png を生成
npm run build             # 難読化・検証して publish/erechnung-studio-v<version>.zip を出力
```

バージョン不一致、manifest やパッケージ内ページが参照するファイルの欠落、言語のキー不足、HTML/JS で使う `data-i18n` キーに対応する文言がない場合、`npm run build` は失敗します。

## ストア用スクリーンショット

```bash
node tools/shoot.js
```

1280×800 のスクリーンショット 5 枚（Chrome ウェブストアと Edge アドオンの要件サイズ）、1400×560 の `promo.png`、440×280 の `erechnung-promo.png` を出力します。各画像は実際のワークスペース画面で、`chrome.*` は `tools/harness/mock-chrome.js` が応答します。Chrome 137+ はコマンドラインの `--load-extension` を拒否するため、拡張機能は実際にはインストールされません。`promo.html` が 1400×560 のタイル本体です。

## ページ

`index.html`（ランディングページ）と `privacy-policy.html` はストア登録と一緒に配布されます。どちらも 6 言語のモデルと小さなレンダラーを持ちます。文言は `tools/make-pages.js` にあり、`node tools/make-pages.js` で `tools/templates/` から 2 ページを再生成します。生成されたマークアップではなくデータを編集してください。`promo.html` は 1400×560 のプロモーションタイルです。

## 構成

```
manifest.json         MV3 manifest（権限、アイコン、popup、service worker）
background.js         service worker：ワークスペースのタブを開く
license.js            ライセンスクライアント（有効化 / 検証 / キャッシュ）
lib/format.js         ドイツ式の整形と解析、金額は整数セント
lib/iban.js           IBAN の検証、整形、正規化
lib/calc.js           明細と税額の計算、端数処理、§ 19、リバースチャージ、Storno
lib/numbering.js      番号形式と年ごとのカウンター
lib/validate.js       必須項目、日付、税務ルール、IBAN、VAT ID の検証
lib/vatid.js          ドイツ VAT ID の形式と ISO 7064 MOD 11,10 チェックディジット
lib/xml-ubl.js        XRechnung 3.0 UBL 2.1 のシリアライズ
lib/pdf.js            pdf-lib による PDF 描画、GiroCode、支払い催促
lib/insights.js       期限超過、顧客サマリー、バックアップ通知、§ 19 上限
lib/storage.js        chrome.storage.local + IndexedDB（請求書とファイル）
lib/backup.js         JSON バックアップと復元
lib/csv.js            全請求書の CSV エクスポート
lib/quota.js          無料枠（Europe/Berlin の暦月）
lib/girocode.js       EPC069-12 GiroCode ペイロード
lib/zip-store.js      年次アーカイブ用 ZIP ライター
lib/i18n.js           chrome.i18n による 6 言語 UI（ドイツ語フォールバック）
lib/vendor/           同梱の pdf-lib と qrcode-generator
app/                  ワークスペース：一覧、エディター、顧客、設定、ライセンス、ヘルプ
popup/                ツールバー popup：入口、枠、最近の請求書、ライセンス
_locales/             6 言語の UI（scripts/locales-data.mjs から生成）
icons/                拡張機能アイコン
scripts/              ビルド、アイコン、言語データと生成スクリプト
tests/                node --test スイート
store-listing/        6 言語のストア説明文
screenshots/          ストア用画像とプロモーションタイル
tools/                撮影ハーネス、ページテンプレートと生成スクリプト
languages/            README_de / es / fr / ja / zh
```

## 既知の制限

- 請求書ドキュメント（PDF / XML）は UI の言語に関係なくドイツ語のままです。
- このバージョンは XRechnung XML と別個の PDF を生成します。ZUGFeRD（CII XML を埋め込んだ PDF/A-3）には対応していません。
- KoSIT バリデーターは同梱しておらず、XRechnung 4.0 も未実装です。正式な検証が必要な場合は会計ソフトまたは公式バリデーターで XML を確認してください。
- 拡張機能はメール送信やクラウド保存を行わず、ダウンロードフォルダにファイルを書き出すだけです。
- デスクトップ版 Chrome と Microsoft Edge 向け（Manifest V3、Chrome 116+）。Google や Microsoft とは関係ありません。
- E-Rechnung Studio は請求書の作成とチェックを支援するツールで、税務・法務の助言ではありません。請求書の法定保存とアーカイブは利用者の責任です。

その他のツールとサポート：https://annmax1983.com/extensions/erechnung
