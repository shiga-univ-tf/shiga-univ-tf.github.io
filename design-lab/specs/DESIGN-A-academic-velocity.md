---
name: "Shiga Univ TF — Pattern A: Academic Precision & Athletic Velocity"
version: "1.0.0"
inspired_by:
  - "Kyoto University (jp-kyoto-u): Two-tier deep navy (#00205b / #001337), zero border-radius, zero drop-shadow, generous body line-height (1.84), selective serif authority"
  - "DESCENTE (jp-descente): High-contrast white + dark navy (#03062f) canvas, full-bleed athletic photography, sharp architectural edges"
  - "Goldwin (jp-goldwin): Technical discipline, global proportional kerning (palt) on headings, lining/tabular numerals (lnum/tnum) for athletic records"
colors:
  brand-navy: "#002b5c"
  brand-navy-deep: "#04162d"
  brand-blue: "#00539b"
  accent-cyan: "#3898ec"
  canvas: "#ffffff"
  surface-cool: "#f2f4f7"
  ink: "#0e1724"
  ink-secondary: "#475467"
  hairline: "#d0d7de"
  hairline-dark: "rgba(255, 255, 255, 0.18)"
typography:
  ja-sans: "'Noto Sans JP', sans-serif"
  ja-serif: "'Shippori Mincho', 'Yu Mincho', YuMincho, serif"
  en-display: "'Barlow Condensed', 'Inter', sans-serif"
rounded:
  none: "0px"
elevation:
  shadow: "none (pure surface & 1px hairline hierarchy)"
---

# DESIGN.md — Pattern A: Academic Precision & Athletic Velocity（知性と規律の王道）

## 1. Visual Theme & Atmosphere
- **コンセプト**: 国立大学体育会としての凛とした知性・礼儀（「挨拶や礼儀などチームを構成していく上で必要な要素は大切に」）と、0.01秒を削り出す陸上競技のストイックな機能美を融合。
- **インスピレーション統合**:
  1. **京都大学 (`kyoto-u`)**: ブランド濃紺とヘッダー深紺の2層使い分け、`border-radius: 0px`（角丸ゼロ）、`box-shadow: none`（影に頼らず面の色差と1pxの罫線のみで階層を構築）、本文行間 `1.84`。
  2. **DESCENTE (`descente`)**: 純黒を使わず深いネイビー（`#0e1724`）で文字を組む品格、フルブリード写真の大胆なトリミング。
  3. **Goldwin (`goldwin`)**: 見出しへの `font-feature-settings: "palt"` と、タイム・記録数値への `tabular-nums lining-nums` 徹底。

## 2. Color Palette & Roles
- **Primary Brand (`#002b5c` / `#00539b`)**: 滋賀大ブルーとアカデミックネイビーの二層構成。
- **Deep Header/Footer (`#04162d`)**: 画面上下を引き締める最深部の紺。
- **Canvas (`#ffffff`) & Cool Surface (`#f2f4f7`)**: 影を使わずにセクションを切り替えるクリーンな面。
- **Ink (`#0e1724`)**: 純黒 `#000000` を避けた知的なダークネイビーインク。

## 3. Typography Rules
- **スローガン・理念見出し**: `Shippori Mincho` / `Yu Mincho`（明朝体）を「共創」および3つの行動指針の見出しに限定使用し、言葉の重みと礼節を表現。
- **欧文インデックス・番号**: `Barlow Condensed` (weight 600–700, tracking `0.14em`) でトラックのレーン番号のような鋭さを付与。
- **本文**: `Noto Sans JP` 15px / `line-height: 1.84` / `letter-spacing: normal`。

## 4. Layout & Component Rules
- **角丸ゼロ (`border-radius: 0`)**: ボタン、カード、フォーム入力欄すべて直角。規律と誠実さを視覚化。
- **1px Hairline Grid**: 「共創の3本柱（主体性・対話力・礼儀と規律）」や「Explore 3カード」を `1px solid #d0d7de` の建築的なグリッドで連結。
- **Do's & Don'ts**:
  - **Do**: 面の明度差（白 ↔ `#f2f4f7` ↔ `#04162d`）と1px罫線だけで情報階層を作る。
  - **Don't**: ふわふわしたドロップシャドウやピル型ボタン（`999px`）を混ぜない。
