# 滋賀大学陸上競技部 公式Webサイト

滋賀大学陸上競技部（彦根キャンパス・大津キャンパス）の公式Webサイト用リポジトリです。

* **公開サイト**: https://shiga-univ-tf.github.io/
* **特徴**:
  * HTML / CSS / JavaScript のみの静的構成（ビルドツール不要・環境構築が簡単）
  * `main` ブランチへマージすると GitHub Actions で自動デプロイ
  * お知らせ・部員紹介・滋賀大記録は **Google スプレッドシート** から自動反映（日々の更新はコード編集不要）

---

## 目次

1. [やりたいこと別ガイド](#やりたいこと別ガイド)
2. [共同作業の進め方](#共同作業の進め方)
3. [ローカルでの動作確認方法](#ローカルでの動作確認方法)
4. [ファイルとフォルダ構成](#ファイルとフォルダ構成)
5. [システムの仕組み](#システムの仕組み)
6. [Google スプレッドシートでのコンテンツ更新](#google-スプレッドシートでのコンテンツ更新)
7. [お問い合わせフォームと設定変更](#お問い合わせフォームと設定変更)
8. [参考資料と設計記録](#参考資料と設計記録)

---

## やりたいこと別ガイド

まずは目的に合わせて、どこを触ればよいかを確認してください。

| やりたいこと | 編集する場所 | コード編集 |
| :--- | :--- | :---: |
| お知らせ・部員紹介・滋賀大記録を追加・更新したい | Google スプレッドシート（[手順](#google-スプレッドシートでのコンテンツ更新)） | 不要 |
| 各ページの文章・見出し・構成を修正したい | `index.html` / `recruit.html` / `members.html` / `records.html` | 必要 |
| 見た目・レイアウト・スマホ表示を調整したい | [`style.css`](style.css) | 必要 |
| サイト内の画像を差し替えたい | [`assets/`](assets/) 内の画像ファイル | 必要 |
| SNS リンク・メールアドレス・スプレッドシート URL を変更したい | [`data.js`](data.js) | 必要 |
| タブ・FAQ・フォーム・CSV 同期などの動きを修正したい | [`app.js`](app.js) | 必要 |
| 新しいページや公開ファイル（`404.html`、`favicon.ico` 等）を追加したい | 対象ファイル + [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) | 必要 |
| デザイン案を見比べたい（検討用） | [`design-lab/index.html`](design-lab/index.html)（ローカルサーバーで確認） | 参照のみ |

---

## 共同作業の進め方

複数人で安全に編集するため、**`main` ブランチへ直接プッシュせず、作業ブランチ → Pull Request（PR）** の流れで進めます。

### 1. 初回セットアップ（手元の PC に取得する）

共有アカウントの使い回しはせず、各自の個人 GitHub アカウントを Organization（[`shiga-univ-tf`](https://github.com/shiga-univ-tf)）に招待して利用します。

```bash
git clone https://github.com/shiga-univ-tf/shiga-univ-tf.github.io.git
cd shiga-univ-tf.github.io
```

### 2. 作業を始める前に最新化してブランチを作る

毎回、作業開始前に `main` を最新にしてから新しいブランチを作成してください。

```bash
git checkout main
git pull origin main
git checkout -b fix/update-recruit-text   # 作業内容がわかるブランチ名にする
```

### 3. ファイルを編集してローカルで動作確認する

編集後、ローカル HTTP サーバー経由で PC・スマートフォンの両方から表示崩れやエラーがないか確認します（[手順](#ローカルでの動作確認方法)）。

### 4. コミット・プッシュして Pull Request を作成する

```bash
git status
git add <変更したファイル>
git commit -m "docs: 新入生向けページの案内文を更新"
git push -u origin <作成したブランチ名>
```

GitHub 上で Pull Request を作成し、他のメンバーに確認してもらってから `main` へマージします。

### 5. 自動公開（GitHub Pages）

`main` にマージされると、[`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) が自動で実行され、数分で公開サイトへ反映されます。進行状況やエラーは GitHub の **Actions** タブから確認できます。

### 共同作業で気をつけるポイント

* **作業前に必ず `git pull origin main` を実行する**（古い状態からの編集による競合を防ぐため）
* **同じファイルを同時に編集しそうなときは事前に共有する**（特に [`style.css`](style.css) や [`index.html`](index.html)）
* **1つの PR はテーマ単位で小さくまとめる**（レビューしやすく、問題があっても戻しやすいため）
* **`photos/` フォルダのローカル写真は GitHub に上げない**（`.gitignore` で除外設定済み。本番に載せる確定画像のみ [`assets/`](assets/) へ配置）
* **新しい公開ファイルを追加したらデプロイ設定も更新する**（[`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) の `Stage public files` に書かれていないファイルは本番サイトに公開されません）

---

## ローカルでの動作確認方法

HTML ファイルを直接ダブルクリック（`file://`）して開くと、ブラウザのセキュリティ制限により **Google スプレッドシートのデータ同期（`fetch()`）が動作しません**。必ずローカル HTTP サーバー経由で確認してください。

### 方法 A: Python を使う（推奨・追加インストール不要）

リポジトリのルートディレクトリで以下を実行します。

```bash
# macOS / Linux
python3 -m http.server 8000

# Windows
python -m http.server 8000
```

ブラウザで `http://localhost:8000` を開くとサイトを確認できます。停止するときはターミナルで `Ctrl + C` を押します。

### 方法 B: VS Code を使う

拡張機能 **「Live Server」** をインストールし、[`index.html`](index.html) を右クリック → **「Open with Live Server」** を選択します。

### デザイン比較ラボの確認方法

ローカルサーバー起動中に `http://localhost:8000/design-lab/` を開くと、デザイン検討用の 4 パターンを比較できます（`design-lab/` は本番サイトには公開されません）。

---

## ファイルとフォルダ構成

本リポジトリは「本番に公開されるファイル」と「開発・運用用ファイル（非公開）」に分かれています。

### 本番サイトに公開されるファイル

| ファイル / フォルダ | 役割・内容 |
| :--- | :--- |
| [`index.html`](index.html) | **トップページ**：ファーストビュー、お知らせ（スプレッドシート連動）、各ページ案内カード、FAQ、お問い合わせ |
| [`recruit.html`](recruit.html) | **新入生向けの情報**：彦根・大津キャンパスの練習時間・場所、見学・体験案内、主将・監督からのメッセージ |
| [`members.html`](members.html) | **部員紹介**：1〜4回生・院生タブ切り替え（入学年度から自動進級・卒業生非表示、選手/マネージャーバッジ表示） |
| [`records.html`](records.html) | **滋賀大記録**：トラック／フィールド／ロード・競歩／混成の男女別一覧と詳細表示（保持者・達成日・大会・会場） |
| [`style.css`](style.css) | PC・スマートフォン共通のスタイルシート（レスポンシブ対応） |
| [`app.js`](app.js) | メニュー開閉、タブ切り替え、FAQ、フォーム検証、Google スプレッドシート CSV 同期 |
| [`data.js`](data.js) | サイト基本設定、公式 SNS、スプレッドシート公開 CSV URL、お問い合わせ先設定を集約したファイル |
| [`assets/`](assets/) | サイト上で使用する画像ファイル（7点） |

### 開発・運用用ファイル（GitHub Pages には公開されません）

| ファイル / フォルダ | 役割・内容 |
| :--- | :--- |
| [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) | `main` 更新時に公開ファイルのみを `_site/` にまとめて GitHub Pages へ自動デプロイする設定 |
| [`design-lab/`](design-lab/) | デザイン検討用の 4 パターン比較ラボ（[`design-lab/index.html`](design-lab/index.html)）と各仕様書（[`design-lab/specs/`](design-lab/specs/)） |
| [`docs/adr/`](docs/adr/README.md) | 技術選定・運用方針の設計判断記録（Architecture Decision Records） |
| [`spreadsheet_templates/`](spreadsheet_templates/) | スプレッドシート作成時の参考用 CSV テンプレート（3ファイル） |
| [`滋賀大陸上部ホームページ構成案.pdf`](滋賀大陸上部ホームページ構成案.pdf) | サイトの仕様・構成の元となる設計資料 |
| [`.gitignore`](.gitignore) | OS・エディタ生成ファイル、`_site/`、`photos/` などの Git 管理除外設定 |

---

## システムの仕組み

* **フロントエンド**: HTML5 / CSS3 / Vanilla JavaScript（フレームワーク・ビルド不要）
* **ホスティング**: GitHub Pages（GitHub Actions による自動デプロイ）
* **コンテンツ管理（CMS）**: Google スプレッドシートの「ウェブに公開（CSV）」をブラウザから直接取得

```text
[ Google スプレッドシート ]
   ├─ ① お知らせシート ──────┐
   ├─ ② 部員紹介シート ──────┼─(公開CSVをブラウザが直接fetch)─▶ [ app.js ] ──▶ 画面描画
   └─ ③ 滋賀大記録シート ────┘

[ GitHub リポジトリ (main) ]
   └─ マージ / push ──▶ [ GitHub Actions (.github/workflows/deploy-pages.yml) ]
                          └─ 公開用ファイルのみステージング (_site) ──▶ [ GitHub Pages ]
```

> **定時実行バッチ（Cron）を使わない理由**: 閲覧者のブラウザがアクセス時に最新の公開 CSV を直接取得し、部員の学年進級も現在日付から自動計算するため、サーバーや定時実行バッチは不要な設計になっています（詳細は [ADR-0002](docs/adr/0002-spreadsheet-cms-and-cron-decision.md) を参照）。

---

## Google スプレッドシートでのコンテンツ更新

お知らせ・部員紹介・滋賀大記録は、部の Google スプレッドシートを編集するだけでサイトに反映されます（※Google 側の反映キャッシュにより、変更がサイトに現れるまで数分かかることがあります）。

### ① お知らせシート（`newsCsvUrl`）

| 列名 | 内容・入力例 |
| :--- | :--- |
| `カテゴリ` | `新歓` / `大会` / `競技情報` など |
| `タイトル` | 表示される見出し（例：`新入生向け 練習見学・体験のご案内`） |
| `状態・日付` | 右端のステータス文言や日付（例：`2026.04.01` / `詳細は順次公開 →`） |
| `リンク先` | 遷移先パスまたは URL（例：`recruit.html`、`records.html`、`members.html`、`https://...`） |

### ② 部員紹介シート（`membersCsvUrl`）

* **学年自動計算**: `入学年度` と現在日時（4月〜翌3月を1年度として自動判定）から「1回生〜4回生」「大学院生（院生）」へ自動振り分けされます。学部5年目以上・大学院3年目以上は自動で非表示になります。
* **役割バッジと自己ベスト欄**: `役割` 列に `マネージャー`（または `MG` 等）が含まれる場合はマネージャーバッジを表示し、種目・記録が空欄の場合は `PERSONAL BEST` 枠を自動で非表示にします。

| 列名 | 内容・入力例 |
| :--- | :--- |
| `入学年度` | 西暦4桁の半角数字（例：`2025`） |
| `課程・区分` | `学部` または `大学院` |
| `氏名` | 例：`山田 翔太` |
| `フリガナ` | 例：`ヤマダ ショウタ` |
| `学部・研究科` | 例：`経済学部` / `データサイエンス学部` / `教育学部` |
| `出身高校` | 例：`彦根東高校` |
| `役割` | `選手` または `マネージャー`（省略時は `選手`） |
| `種目1` / `記録1` 〜 `種目5` / `記録5` | 複数種目の自己ベスト（例：`種目1`=`100m`、`記録1`=`11秒07`）。`自己ベスト` 列によるテキスト入力にも対応 |
| `一言` | コメント（`「` で始まっていない場合は自動で `「...」` で囲まれます） |

> **注記**:
> * [`spreadsheet_templates/02_部員紹介テンプレート.csv`](spreadsheet_templates/02_部員紹介テンプレート.csv) は旧仕様の列構成（`見出し種目,専門種目,自己ベスト`）のまま残っています。新規シート作成時は上記表の列構成（`役割,種目1,記録1,...`）を使用してください。
> * [`members.html`](members.html) には、CSV 読み込み前のフォールバック表示として架空の掲載例と注記が残っています。

### ③ 滋賀大記録シート（`recordsCsvUrl`）

| 列名 | 内容・入力例 |
| :--- | :--- |
| `カテゴリ` | `トラック` / `フィールド` / `ロード・競歩` / `混成` のいずれか |
| `性別` | `男子` または `女子` |
| `種目` | 例：`100m（電動）` / `走高跳` / `十種競技` |
| `記録` | 例：`10秒80` / `1m94` / `4655点` |
| `記録保持者` | 例：`太田 成宣` |
| `達成日` | 例：`2009年10月20日` |
| `大会` | 例：`学年別` / `関西インカレ` |
| `会場` | 例：`長居第二` / `皇子山` |

<details>
<summary>スプレッドシートを新しく作り直して CSV 公開 URL を差し替える手順（通常は不要）</summary>

1. Google スプレッドシートのメニューから **「ファイル」→「共有」→「ウェブに公開」** を開きます。
2. 公開対象として各シートを選択し、形式に **「カンマ区切り形式（.csv）」** を選んで「公開」をクリックします。
3. 発行された URL を [`data.js`](data.js) の `SITE_DATA.googleSheetConfig`（`newsCsvUrl` / `membersCsvUrl` / `recordsCsvUrl`）へ設定します。

</details>

---

## お問い合わせフォームと設定変更

連絡先や SNS などのサイト設定はすべて [`data.js`](data.js) の `SITE_DATA` に集約しています。

* `siteConfig`: 団体名（メール件名などに使用）
* `socialConfig`: 彦根・大津キャンパスの公式 Instagram アカウント情報
* `googleSheetConfig`: 各シートの公開 CSV URL、学年計算の基準年度（通常は `null` で自動判定）
* `contactConfig`: お問い合わせ受信先メール（`yahooEmail`）とフォーム送信先（`endpointUrl`）

### お問い合わせフォームの送信方式

* **現状（`endpointUrl: ""`）**: フォームの「送信する」を押すと閲覧者のメールアプリが起動し、`yahooEmail`（`shiga_univ_tf@yahoo.co.jp`）宛のメール作成画面（`mailto:`）が開きます。
* **フォームから直接送信へ切り替える場合**: Formspree または Google Apps Script（GAS）Web アプリを作成し、POST 受信 URL を `contactConfig.endpointUrl` に設定してください（JSON `{ name, email, message }` が POST されます）。

---

## 参考資料と設計記録

「なぜこの技術・運用方針になっているのか」や、引き継ぎ・再構築時の背景を確認したい場合は以下を参照してください。

* [滋賀大陸上部ホームページ構成案.pdf](滋賀大陸上部ホームページ構成案.pdf)（サイト設計の元資料）
* [設計判断記録（ADR）一覧](docs/adr/README.md)
  * [ADR-0001: 静的サイト構成と GitHub Pages によるホスティング採用](docs/adr/0001-github-pages-hosting.md)
  * [ADR-0002: GoogleスプレッドシートCMS連携方式と定時実行バッチ（Cron）の採否](docs/adr/0002-spreadsheet-cms-and-cron-decision.md)

<details>
<summary>別リポジトリへ移行・再設定するときの GitHub Pages 設定メモ</summary>

1. 対象リポジトリの **Settings** > **Pages** を開く
2. **Build and deployment** の **Source** を **`GitHub Actions`** に設定する
3. `main` へプッシュ（または **Actions** タブから `Deploy static site to GitHub Pages` を手動実行）すると公開されます

</details>
