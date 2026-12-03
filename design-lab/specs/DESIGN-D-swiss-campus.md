---
name: "Shiga Univ TF — Pattern D: Swiss Civic & Campus Dual-Hub"
version: "1.0.0"
inspired_by:
  - "Digital Agency Japan DADS (jp-digital-go): WCAG 2.2 AA/AAA contrast discipline, inverse size-to-tracking scale, 44px touch targets, crystal-clear information architecture"
  - "Apple (apple): Gallery-clean white canvas (#fbfbfd), zero overlay obstruction on photography, crisp #00539b / #0066cc action blue"
  - "Linear (linear.app): Architectural 12-column bento cells with 1px hairline borders, monospace metadata tags, zero visual clutter"
colors:
  canvas: "#fbfbfd"
  surface: "#ffffff"
  surface-subtle: "#f1f5f9"
  brand-blue: "#00539b"
  brand-blue-strong: "#003d75"
  ink: "#111827"
  ink-muted: "#4b5563"
  border: "#e2e8f0"
  border-strong: "#cbd5e1"
  focus-ring: "#ffd43d"
rounded:
  xs: "6px"
  md: "12px"
  lg: "18px"
---

# DESIGN.md — Pattern D: Swiss Civic & Campus Dual-Hub（超整理・2キャンパス＆ギャラリー型）

## 1. Visual Theme & Atmosphere
- **コンセプト**: 「彦根キャンパス × 大津キャンパス」という2拠点体制の情報整理と、部員たちが撮影した写真の**本来の鮮やかな色彩（青空・青トラック・緑の芝生）を一切暗くせずに見せる**ギャラリー設計を両立した、最高峰のユーティリティ＆クリーンデザイン。
- **インスピレーション統合**:
  1. **デジタル庁 DADS (`jp-digital-go`)**: 誰にとっても迷わない情報階層、4.5:1以上の厳格なコントラスト、文字サイズに反比例する字間設計（大見出し `0`、中見出し `0.01em`、本文 `0.02em`）、44×44px以上のタップ領域。
  2. **Apple (`apple`)**: 文字を写真の上に重ねて暗くするのではなく、**クリーンな白キャンバス上にタイポグラフィを置き、その下にワイドなパノラマギャラリーとして写真を100%無加工の発色で配置**する手法。
  3. **Linear (`linear.app`)**: 1pxの精密なボーダーで区切られたモジュラー・ベントーグリッドと、`JetBrains Mono` / `Noto Sans Mono` による日付・キャンパスメタデータの整然とした表示。

## 2. Color Palette & Roles
- **Gallery White (`#fbfbfd` / `#ffffff`)**: 写真の色を最も美しく引き立てる美術館の壁のような白。
- **Shiga Civic Blue (`#00539b`)**: リンク、プライマリボタン、アクティブインジケーターに一貫使用。
- **DADS Focus Yellow (`#ffd43d`) + Blue Outline**: キーボード操作時の高い視認性を担保。

## 3. Typography Rules
- **Inverse Tracking Scale (DADS準拠)**:
  - Hero Display (56–72px): `letter-spacing: -0.01em`, `line-height: 1.15`
  - Section H2 (32px): `letter-spacing: 0.01em`, `line-height: 1.45`
  - Body (16px): `letter-spacing: 0.02em`, `line-height: 1.75`
- **Monospace Labels**: 日付・キャンパス識別・記録タイムに等幅フォントを使用し、情報ポータルとしての信頼感を高める。

## 4. Layout & Component Rules
- **Unobstructed Panorama Hero**: 上段にスローガン「共創」＋リード文＋2キャンパス即時ショートカット、下段にワイド16:7パノラマフレームで青トラック写真をノーオーバーレイ表示。
- **Dual-Campus Status Hub**: ファーストビュー直下に「彦根キャンパス」「大津キャンパス」の練習日・場所・Instagram直通カードを並列配置し、新入生が自分のキャンパスの情報へ1秒で到達できる。
