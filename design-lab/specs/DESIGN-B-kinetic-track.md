---
name: "Shiga Univ TF — Pattern B: Kinetic Track & Field"
version: "1.0.0"
inspired_by:
  - "Nike (nike): Photography-first kinetic energy, towering condensed uppercase display lockups (line-height 0.92), stark pill-shaped CTAs (9999px)"
  - "BMW M (bmw-m) & Ferrari (ferrari): Near-black trackside bands (#070d18), signature tricolor/track-lane divider stripes, dramatic full-bleed motion imagery"
  - "Stripe (stripe): Crisp blue-tinted light sections (#f6f9fc) alternating with deep dark performance bands, tabular numerals for athletic records"
colors:
  track-blue: "#00539b"
  electric-lane: "#1d8cf8"
  shiga-green: "#108558"
  dark-stadium: "#070f1d"
  dark-card: "#101c30"
  canvas-light: "#ffffff"
  canvas-ice: "#f5f8fc"
  ink: "#0b1526"
  ink-muted: "#5b6b82"
rounded:
  card: "16px"
  pill: "9999px"
---

# DESIGN.md — Pattern B: Kinetic Track & Field（躍動感・スピード＆データ特化）

## 1. Visual Theme & Atmosphere
- **コンセプト**: 高校生・新入生がサイトを開いた0.5秒で「滋賀大陸上部、かっこいい！」と心拍数が上がる、アスリート＆スタジアム仕様のダイナミックデザイン。
- **インスピレーション統合**:
  1. **Nike (`nike`)**: 写真が絶対的主役。タイトな行間（`0.92`）の超大型コンデンス欧文と、迷いなく押せるピル型（`border-radius: 9999px`）CTA。
  2. **BMW M (`bmw-m`) & Ferrari (`ferrari`)**: ナイトゲームやスタジアムの緊張感を思わせるダークバンド（`#070f1d`）と、滋賀大のアイデンティティ（彦根ブルー × 大津ブルー × 部旗グリーン）を象徴する3色スピードストライプ。
  3. **Stripe (`stripe`)**: ダークバンドと爽やかなアイスホワイト面（`#f5f8fc`）の交互切り替え、および「滋賀大記録ボード」における精密な `tabular-nums` 表示。

## 2. Color Palette & Roles
- **Stadium Dark (`#070f1d` / `#101c30`)**: ヒーローおよび「SHIGA RECORDS ハイライト」帯に使用し、写真と白文字のコントラストを最大化。
- **Track Blue (`#00539b`) & Electric Lane (`#1d8cf8`)**: ブルートラック（HATOスタジアム・皇子山）とリンクする鮮やかなブルー。
- **Banner Green (`#108558`)**: 滋賀大学陸上競技部の緑の部旗・横断幕から抽出したセカンダリアクセント。

## 3. Typography Rules
- **Display**: `Barlow Condensed` Italic 800（大文字・ネガティブ〜ゼロトラッキング）× `Noto Sans JP` Black 900。
- **Record Numerals**: `Barlow Condensed` 700 (`font-variant-numeric: tabular-nums`) で 100m・1500m などのタイムを電光掲示板のように表示。

## 4. Layout & Component Rules
- **Bento Grid（非対称ベントーグリッド）**: 「滋賀大陸上部を知る」セクションを均等3列ではなく、メインの大判カード＋2枚のサブカードによる動きのある Bento Grid で構成。
- **Pill CTAs (`9999px`)**: すべての主要アクションをピル型に統一し、疾走感とモダンな操作感を演出。
