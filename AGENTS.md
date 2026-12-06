# AGENTS.md — PenchantManufacture ImageAssets 共通エージェント指示書

このファイルは **Codex**、**Claude Code**、**GitHub Copilot** が共有する
PenchantManufacture リポジトリ固有指示の **唯一の正（SSOT）** です。
`CLAUDE.md` は `@AGENTS.md` の参照入口であり、詳細指示を重複記載しません。

姉妹プロジェクト **Secvier_ImageAssets** と同じ設計思想・命名規則・ビルドフローを踏襲します。

---

## プロジェクト概要

各種SNSおよびチャットサービス（Discord・Misskeyなど）向けに、
**RadianN_kswg / ラジアン（柏木主税）による独自フォント PenchantManufacture** と
**Claude による Agent 機能** によって制作するカスタム画像アセット／グリフ素材リポジトリです。

現時点では **フォントグリフを起点とした画像アセット生成パイプラインの初期設定** を収録します。
フォント（`assets/fonts/PenchantManufacture.otf`）から各グリフをアウトライン化SVGとして抽出し、
透過PNGへ変換するまでの土台を提供します。

**著作権者**: RadianN_kswg / ラジアン（柏木主税） / **ライセンス**: CC BY 4.0

---

## 作字・フォントアセット制作のコンセプト

拡張計画（[docs/GLYPH_EXTENSION_PLAN.md]）の収録判断を貫く原則。新カテゴリの
提案・取捨選択・保留判断はすべてこの基準に照らして行うこと。

1. **工業デカールとしての実用性** — 型番・仕様・単位・図面注記・数式・論理式など、
   技術コミュニケーションをカスタム絵文字で「組版」するための文字体系。
   装飾ではなく短縮入力の実装であり、チャットで実際に打てる・検索できることが価値。
2. **文字（字形）であること** — 収録対象は文字であって図形ではない。
   線幅・縦帯（OS/2 win 帯契約）・サイドベアリングという**字形契約**の恩恵を
   受けるものを優先する。図形・ピクトグラム的な記号（チェック・幾何図形・
   安全標識・キーボード記号・電気記号 = Z 保留枠）は、汎用図版でも代替でき、
   作字の必要性・容易性がコストに釣り合わないため凍結する。
3. **文字体系ごとの完結性** — ラテン（アクセント込み）→ギリシャ→キリル→
   数式・単位→論理と、技術文書に現れる字種を**体系単位**で揃える。
   中途半端な虫食い収録より、1 体系を作り切ることを優先する。
4. **同形は作らない** — 字面が一致する字は別名運用（エイリアス）と描画一致統合で
   吸収し、絵文字点数を増やさない（µ⇔μ、Å⇔Å、∅⇔Ø、⊥ の垂直/falsum 兼用など）。
5. **半角系／全角系の分業** — 本家はプロポーショナル半角系。全角メトリクスが
   前提の和文（括弧・約物・かな）は **PenchantManufacture-CJK** で扱い、本家には収録しない
   （CJK 版は 2026-12-06 の v0.3.0 からプロポーショナル。等幅版 v0.2.0 は凍結）。
   CJK 版も **CC BY 4.0**（2026-09-08 に有料頒布計画を撤回し本家と統一。
   アプリ等へのソフトウェア埋め込みを想定用途とするため）。
6. **メトリクス契約の維持** — 「フォント登録メトリクス（win 帯・advance 幅）を
   そのまま信頼してビルドできる」よう作字側で調整する。ビルドは配置を動かさない
   （「配置の基準」参照）。win 帯の変更は Discord 全点再登録を招くため避ける。
7. **命名・検索性** — トークン・別名の規則は [docs/EMOJI_TECHCODE_SPEC.md] が SSOT。
   保留・移管したカテゴリのトークンも予約済みとして凍結し、再利用しない。
8. **1 行スコープ** — 収録対象は **1 行で完結する技術表記**（型番・仕様・単位・図面注記・
   化学反応式・1 行に収まる数式）まで。分数の 2 行組版・大型演算子の上下引数・行列式・
   可変高括弧は **下流プロダクト `PenchantManufacture_ImagePipeline` の責務**であり、
   本リポジトリでは作字も合成もしない（下記「下流プロダクト」節、
   [docs/GLYPH_EXTENSION_PLAN.md] §0）。

---

## 下流プロダクト `PenchantManufacture_ImagePipeline`

多段数式・分数・行列式のような**複数行にまたがる組版**は、カスタム絵文字では実現できない
（MFM に行間・列揃えの制御機構が無く、ブラウザが CSS 高さで任意倍率に縮小描画するため
列が揃わない）。これらは本リポジトリを **git サブモジュール**として持つ別プロダクト
`PenchantManufacture_ImagePipeline` が、Bot／アプリ向けの**画像生成**として担う。

| 項目 | 内容 |
| --- | --- |
| 責務 | 分数・大型演算子の上下引数・行列式・多段数式・可変高括弧の**画像組版** |
| サブモジュール名 | 本リポジトリは ImagePipeline 側に **`basis/`** として取り込まれる |
| 入力 | **`src/glyphs/` の SVG ＋ フォントの実メトリクス**（`assets/fonts/PenchantManufacture.otf`） |
| 使わないもの | `dist/glyphs_decal*/` のデカール PNG。ハロー 10px ＋ キーライン 6px が字間に二重に入り、密な数式で字がくっつくため |
| 既存資産の再利用 | `scripts/generate_roman.py` が既に「フォントの GPOS カーニングを読んで合成 SVG を組む」実装を持つ。多段組版はその自然な拡張として実装する |

**本リポジトリ側の帰結**

- 絵文字 PNG の**幅をグリッドへ量子化しない**。ImagePipeline は SVG を直接読むため受益者が
  居らず、量子化は全点再生成と Misskey 全点再インポートのコストだけが残る
  （[GLYPH_EXTENSION_PLAN.md] §0-2）。
- 可変高括弧の上端／下端／延長片は「文字ではなく図形」であり、作字コンセプト原則 2 に反する。
  **本家では作字しない。**
- サブモジュール参照は ImagePipeline 側から張る。本リポジトリは下流を知らずにビルドできる
  状態を保つこと（`scripts/` に ImagePipeline 向けの分岐を入れない）。

---

## カスタム絵文字 点数の上限

**Misskey 3500 点**を上限とする（ピッカーの一覧性とサーバーストレージのため。
zip 一括インポートなので登録の手間は点数に比例しない）。

| 時点 | 点数 | 内訳 |
| --- | --- | --- |
| v4.0-release | 2252 | 396字 × 5 ＋ 合成ローマ数字 54 × 5 ＋ スペーサ 2（v4.0-beta から点数不変） |
| ＋ `0` `⁰` `₀` の別字形（現行） | **2267** | ＋ 別字形 3字 × 5（`n0n` `sup0n` `sub0n`。下記「別字形」節） |
| 実装予定分を加算 | **2497** | ＋ 46字 × 5（[GLYPH_EXTENSION_PLAN.md] §6-2） |
| 凍結枠を将来解凍しても | 2742 | ＋ C2 15字 / P2c 14字 / P7b 20字 × 5 |

> 実装予定 46 字のうち `⌀`(`dia`) は `Ø`(`uosk`) と描画一致統合される可能性があり、
> 統合された場合は 45 字 / 225 点 / **2492 点**になる（`dedupe_renders` がビルド時に機械判定）。

> **TODO（未定義）**: **Discord へ登録するサブセットの選定基準が、どの docs にも書かれていない。**
> Discord は 1 サーバー 50〜250 枠のため既定（墨）396 字ですら全点は入らない。
> 現状は複数サーバー分割・ブースト段階での運用が前提だが基準が明文化されていないため、
> Discord 対応の要件定義を行う際に [docs/EMOJI_TECHCODE_SPEC.md] §3 へ追記すること。

---

## 収録グリフ（PenchantManufacture v4.0-release）

`_original-fonts/penchant-manufacture_v4.0-release/収録グリフ.txt` に記載の作者公式グリフ
（v4.0-beta から収録字の増減なし）:

```
ASCII可視記号・数字・英大文字・英小文字 : U+0021–U+007E（94字）
ギリシャ大文字                         : Α Β Γ Δ Ε Ζ Η Θ Ι Κ Λ Μ Ν Ξ Ο Π Ρ Σ Τ Υ Φ Χ Ψ Ω（24字）
ギリシャ小文字                         : α β γ δ ε ζ η θ ι κ λ μ ν ξ ο π ρ ς σ τ υ φ χ ψ ω（25字）
曲がり引用符                           : ' ' " "（U+2018 U+2019 U+201C U+201D）
上付き                                 : ⁰¹²³⁴⁵⁶⁷⁸⁹ ⁱ ⁿ ⁺ ⁻ ⁼ ⁽ ⁾（17字）
下付き                                 : ₀₁₂₃₄₅₆₇₈₉ ₙ ₊ ₋ ₌ ₍ ₎（16字）
キリル大文字                           : А Б В Г Д Е Ё Ж З И Й К Л М Н О П Р С Т У Ф Х Ц Ч Ш Щ Ъ Ы Ь Э Ю Я（33字）
キリル小文字                           : а б в г д е ё ж з и й к л м н о п р с т у ф х ц ч ш щ ъ ы ь э ю я（33字）
ラテン拡張 大文字                      : À Á Â Ã Ä Å Ç È É Ê Ë Ì Í Î Ï Ñ Ò Ó Ô Õ Ö Ø Ù Ú Û Ü Ý Ÿ Ā Ē Ī Ō Ū（33字）
ラテン拡張 小文字                      : à á â ã ä å ç è é ê ë ì í î ï ñ ò ó ô õ ö ø ù ú û ü ý ÿ ā ē ī ō ū（33字）
合字・特殊                             : Æ æ Œ œ ẞ ß ı（7字）
算術記号                               : × ÷（2字）
科学・数式記号                         : ± ∓ ℓ ℧ ℏ ℮ √ ∛ ∜ ≈ ≠ ≤ ≥（13字）
数式演算子（v3.4追加）                 : ∞ ∂ ∇ ∈ ∉ ∋ ⊂ ⊃ ⊆ ⊇ ∩ ∪ ∴ ∵ ∝ ≡ ≅ ∅（18字）
論理・証明記号（v3.4追加）             : ∀ ∃ ∄ ¬ ∧ ∨ ⊻ ⊤ ⊢ ⊨ ∎（11字）
参照・校正記号（v3.4追加）             : © ® ※ ¶ § № † ‡ ™（9字）
通貨（v3.4追加）                       : ¥ € £ ¢ ₩ ₽ ¤（7字）
可読補助（v3.4追加）                   : · … ‰ ‱ – —（6字）
ローマ数字（v4.0追加）                 : Ⅰ Ⅱ Ⅲ Ⅳ Ⅴ Ⅵ Ⅶ Ⅷ Ⅸ Ⅹ Ⅺ Ⅻ ⅰ ⅱ ⅲ ⅳ ⅴ ⅵ ⅶ ⅷ ⅸ ⅹ ⅺ ⅻ（24字）
```

v3.0-release（Version 1.005）で **ギリシャ小文字 α–ω と ß が新規追加**され、
v3.1-release（Version 1.007）で **上付き17字・下付き16字・キリル66字が追加**、
α の字形が修正された。
v3.2-beta で **アクセント付きラテン66字・合字系7字・`×` `÷` の計74グリフが追加**され、
`ß` の字形が変更された。英小文字 a–z は独立グリフとして x-height・アセンダ・
ディセンダ（g/j/p/q/y は base line 下 ~101/1000 まで伸びる）を持つ。
v3.3-beta（Version 1.008）で **科学・数式記号13字が追加**され、
`+ - < = > ^ ~ i j r s t ν × ÷ ² ³ ¹` と上付き17字・`₋` の計33字の字形が改善された。
トークン・サブカテゴリは `glyph_tokens.py` の `SCIENCE_SYMBOL_TOKENS` /
`GLYPH_NAME_OVERRIDES`（`uni210f`→`hbar` 等の可読名）で定義し、サブカテゴリ
**「数式記号」** に v3.2 の `×` `÷` も併合した（Misskey は一括インポートで
カテゴリごと更新されるため移動コストは無い）。
v3.4-release（Version 1.009）で **拡張記号51字が追加**された:
数式演算子の残り17字＋`∅`（B1。`∅` は Ø の別名運用から独立作字へ格上げ）、
論理・証明記号11字（B15）、参照・校正記号9字（B4）、通貨7字（B6）、可読補助6字（B7）。
`* / %` などのグリフも変更・改善された。トークンは `glyph_tokens.py` の
`MATH_EXT_TOKENS` / `LOGIC_SYMBOL_TOKENS` / `REF_SYMBOL_TOKENS` / `CURRENCY_TOKENS` /
`READABILITY_TOKENS`（すべて文字キー）で定義し、サブカテゴリ **「論理記号」「参照記号」
「通貨」** を新設（数式演算子は「数式記号」へ、可読補助は「記号ほか」へ併合）。
win 帯（793/198）は不変のため、既存絵文字の再登録は不要。
v4.0-beta（Version 1.010）で **ローマ数字24字（Ⅰ–Ⅻ / ⅰ–ⅻ）が追加**された
（詳細は次節）。既存グリフでは `‰` `‱` の2字のみ座標の丸め直し（再出力）があるが、
フレーム・字形とも実質不変（サブピクセル差）。win 帯（793/198）も不変。
v4.0-release（2026-09-10）で **`w` `ω` とローマ数字 `Ⅸ Ⅹ Ⅺ Ⅻ` / `ⅸ ⅹ ⅺ ⅻ` の
字形が変更・改善**された。収録字（cmap 415 / 実グリフ 416）・トークン・win 帯・
描画一致統合（9 グループ）はすべて beta と同一で、絵文字点数 2252 も不変。
`name` テーブルのバージョン文字列は **Version 1.010 のまま据え置き**（beta と同値）
なので、版の識別は `_original-fonts/` のフォルダ名と README.txt の更新履歴で行う。

### ローマ数字対応（v4.0）— 専用ビルド generate_roman.py

v4.0 のローマ数字は、通常グリフと**コンセプトが異なる**:

1. **字幅が構成文字数分の advance** を持つ（Ⅷ = 1036 units ≈ 1.04 em で em 超え）。
2. **「Ⅹ」「ⅹ」の直後に来るローマ数字**（Ⅲ〜Ⅻ）に GPOS カーニング（字詰め、
   −42〜−51 units）が定義されており、Ⅹ を連結すると **XIII〜XXXIX（13〜39）** を
   1 つの字面として組める（21・22 は Ⅹ＋Ⅺ・Ⅹ＋Ⅻ。Ⅹ＋Ⅰ／Ⅹ＋Ⅱ のペアは無い）。

単独グリフ24字は通常パイプライン（extract → decal）でそのまま処理されるが、
カスタム絵文字は 1 枚ずつ独立した画像のため**絵文字を並べてもカーニングは働かない**。
そこで専用スクリプト **`scripts/generate_roman.py`** が 13〜39（大小54点）を
フォントのカーニングを適用した**合成SVG（横長 viewBox）→ 合成デカール**として
事前生成する。デカール描画は `generate_decal.py` の実装（SDF・5スキーム・シード）を
共用し、質感・縁取り・配置契約（win 帯）を単独グリフと完全に揃える。

- 合成ソース: `src/glyphs_roman/roman_{u|l}{13..39}.svg`（配置フレーム埋め込みは通常グリフと同規約）
- 出力: `dist/glyphs_roman/{variant}/`（幅可変・**Misskey 専用**）。正方形版は生成しない —
  横長の合成字は Discord の正方形スロットでは字が小さくなりすぎるため、
  **Discord はローマ数字の単独グリフ24字（`dist/glyphs_decal_square/`）のみ登録**する運用
- 対応表: `docs/glyph_romans.json`（`build_misskey_zip.py` が絵文字エントリ化に使用）
- トークン: 大文字 `rom1`〜`rom39` / 小文字 `lrom1`〜`lrom39`（`glyph_tokens.py`。
  サブカテゴリは大小共通の **「ローマ数字」**）
- `Ⅰ Ⅴ Ⅹ` はラテン `I V X` とセリフ付きの独立作字＋別 advance で描き分けられており、
  `dedupe_renders` の統合は発生しない（実測確認済み）
- advance が viewBox を超える幅広グリフ（Ⅷ ⅷ）のため、`generate_decal.frame_box` は
  キャンバス境界へクランプせず PIL crop の透明パディングで登録メトリクスどおりの
  余白を保つ（範囲内のグリフでは従来と同一出力）

### 別字形（数字 `0` `⁰` `₀` の numeral 形）— バリアント OTF

同じコードポイントに字形を 2 つ持たせたい字は、**字形だけを差し替えたバリアント OTF** を
`assets/fonts/` に並べて同梱し、その 1 字だけを追加抽出して**別の絵文字として並存**させる。
現在の対象は数字 `0`（U+0030）と、上付き `⁰`（U+2070）・下付き `₀`（U+2080）の 3 字。

| 字形 | トークン | 抽出元 | 特徴 |
| --- | --- | --- | --- |
| 標準（既定） | `n0` / `sup0` / `sub0` | `PenchantManufacture.otf` | 斜線が縁につながる。英大文字 `O` と明確に区別できる |
| numeral 形 | `n0n` / `sup0n` / `sub0n` | `PenchantManufacture-zero-numeral.otf` | 斜線が縁から離れて浮く。`O` との見分けを比較的重視しない場面向け |

- バリアント OTF は作者が書き出したもの（`0` は 2026-10-05、`⁰` `₀` は 2026-11-16 に追加。当初は
  `v4.1-alpha` として分かれていたが、v4.0-release のバリアントという位置づけに改めた）。原本は
  `_original-fonts/penchant-manufacture_v4.0-release/PenchantManufacture-zero-numeral.otf`。
  本体 OTF との差は **この 3 字の輪郭と advance 幅（`0` 455 → 456、`⁰` 243 → 258、`₀` 239 → 258）だけ**で、
  cmap・GSUB・GPOS・name・win 帯はすべて同一（`name` も同名なので、2 つを同時に OS へインストールすることはできない）。
- 抽出: `extract_glyphs.VARIANT_FONTS` の `(フォント, コードポイント, 別字形名)` を読み、
  `src/glyphs/` へ `char_zero_numeral_0030.svg` / `char_zerosuperior_numeral_2070.svg` /
  `char_zeroinferior_numeral_2080.svg`（ステムは `char_{AGL}_{別字形名}_{CP}`）を書き出す。
  以降の png / decal / zip は通常グリフと同じ経路で処理される。
  `extract_all` は引数 `variant_fonts` を渡されたときだけ別字形を足す（`build.py` と
  `extract_glyphs.py` の CLI が `VARIANT_FONTS` を渡す）。`extract_all` を import して別のフォントに
  使う下流（CJK の `build_cjk.py` / `build_font.py`）へは別字形が混ざらない。
- 命名: `glyph_tokens.GLYPH_VARIANT_TOKENS`（`zero_numeral` → `n0n`、`zerosuperior_numeral` → `sup0n`、
  `zeroinferior_numeral` → `sub0n`）。絵文字名は後置タグを足した `n0np` / `sup0npr` / `sub0nph` など。
  サブカテゴリは既定字と同じ（「数字」「上付き」「下付き」）。
- 文字列コンバーター: 「0 の字形」で numeral を選ぶと、`0` `⁰` `₀` の変換先をまとめて numeral 形へ切り換える
  （選択肢は `zero_styles`、差し替え表は `zero_numeral_tokens`。`character_map` 自体は常に標準の字形を指す）。
- 別字形を増やすときは、OTF を `assets/fonts/` に置き、`VARIANT_FONTS` と
  `GLYPH_VARIANT_TOKENS` に 1 行ずつ足す。コンバーターで切り換えるなら選択肢も足す。

v3.1 以前は cmap にアクセント付きラテン 56 コードポイントが登録されていたが、
**すべて無印の基底グリフへ再マップ**されていた（`café` が `cafe` と表示される状態）。
v3.2-beta でこの 56 字すべてに実アウトラインが与えられ、さらに `Œ œ Ā–Ū ā–ū Æ æ ẞ ı`
が新規 cmap として追加された。**`glyph_aliases.json` の異体字エイリアスは 0 件**になった。

対応言語: 英語（米・英）／ドイツ語／フランス語／イタリア語／日本語ローマ字（ヘボン式長音
`ā ē ī ō ū`・訓令式 `â ê î ô û`）に加え、スペイン語・ポルトガル語・北欧語の大半。
詳細は [docs/DIACRITIC_EXTENSION_PLAN.md] 参照。**ギリシャ文字のアクセント（モノトニック
20字）は未着手**。

**分音記号の配置帯**（既存の縦バンドを侵さないための規格。作字時に順守すること）

| 帯 | y 範囲 | 高さ | 用途 |
| --- | --- | --- | --- |
| 上帯（大文字用） | 660.5 – **792.5** | 132 | `Ä Ö Ü À É Î Ā` 等。上端は `Ё Й` と同一 |
| 中帯（小文字用） | 462.3 – **594.4** | 132 | `ä ö ü à é î ā` 等。上端は `ё й` と同一 |
| 下帯（下付き用） | **−198.1** – 0 | 198 | `Ç ç` のセディーユ |

上帯と中帯は高さが等しく、**記号パーツを 198.2 units 平行移動しただけ**の関係にある。
`ì î ï í ī` は `ı`（dotlessi, U+0131）を土台とし、i のドットを除去してある。

上付き・下付きは当初「合成」で作る計画だったが、**作者が実グリフとして作字した**ため
`generate_decal.py` に合成処理は不要（既存グリフと同じ経路でそのまま処理される）。

### 配置の基準（v3.3 で「フォント登録メトリクスをそのまま信頼」へ変更）

**v3.3-beta 以降、グリフの配置はビルド側で一切動かさない。** 作者が
`usWinAscent=793 / usWinDescent=198` をインク帯に一致するよう登録し、
「登録されている横幅・上下位置のままカスタム絵文字へビルドできる」よう
作字側で調整した（大型算術記号・アクセント記号を含む全グリフがこの契約に収まる）。
これを受けてパイプラインは:

- **縦**: `extract_glyphs.metrics_fit` が **OS/2 win 帯 [−198, 793]** を全グリフ共通の
  固定バンドとして使う（`compute_vertical_fit` によるインク実測の動的算出は廃止）。
  スケールは `viewbox / upm`（win 帯が em を超えた場合のみ縮小）。
- **横**: デカールのクロップは **advance 幅 ∪ インク**（`extract_glyphs` が SVG に
  埋め込む配置フレームを `generate_decal.frame_box` が読む）。正のサイドベアリングに
  よる字間は絵文字の余白として保持され、負のサイドベアリング（`√ ∛ ∜` の笠の
  右超過、`j` の尾など 24 字）のインクも切り落とさない。
- 帯を逸脱するインクは `extract_glyphs.py` が **WARN** で検出する（現行 v4.0-release は逸脱ゼロ）。

利点: フォント更新でインク実測が変わっても配置・出力が揺れない（v3.1→v3.3 で起きた
全点サブピクセルシフトや描画一致統合の入れ替わりが再発しない）。作字側で意図した
字間・上下位置（上付き数字と `∛ ∜` の頭揃えなど）がそのまま絵文字組版に現れる。

> **歴史**: v3.0 以前はベースラインをアセンダー固定で置き、`Ё Й` の頭が切れていた。
> v3.1–v3.2 はインク実測からベースラインを動的算出（縦バンド 440px → 508px、
> 既存グリフ 86.6% 縮小）。v3.3 で上記のメトリクス契約に置き換え、実測依存を廃止した。

> **フォント更新時に必ず確認すること**
> `extract_glyphs.py` の WARN（win 帯逸脱）が出たら、そのグリフは頭や尾が
> クリップされる。作者に「win 帯内に収める」か「win メトリクスの更新」を依頼する。
> win 帯自体が変わると全グリフの縦位置・サイズが変わり、**Discord 登録済み絵文字の
> 全点手動再アップロード**が必要になるため、帯の変更は避けるのが望ましい。

### 制作途中グリフの除外

作者が調整中の字は、絵文字として公開すると差し替え時に登録済み絵文字を作り直す羽目に
なるため、`extract_glyphs.py` の `PENDING_RANGES` に挙げた範囲を **既定でスキップ** する。
`--include-pending` で一時的に含められる。

**現在 `PENDING_RANGES` は空**（v3.1-release でキリル全66字が確定し除外を解除）。
今後グリフが作字中の状態で追加された場合は、この表に範囲を足すだけでビルド対象外にできる
（他スクリプトの変更は不要）。

### 別バージョンのフォントでビルドする

フォントを読むのは inspect / extract / roman の 3 ステップだけなので、`--font` を渡せば
`assets/fonts/` を差し替えずに任意の OTF でビルドできる。開発版フォントの試写に使う。

```bash
python scripts/build.py --font "_original-fonts/.develop/penchant-manufacture_vX.Y-develop/PenchantManufacture.otf"
```

> `_original-fonts/` は `.gitignore` 対象のため、開発版でのビルドは**そのフォントを持つ
> 環境でのみ**再現できる。release になったら `assets/fonts/` を差し替え、
> `--font` 指定なしの通常ビルドへ戻すこと（差し替えはコミット履歴を残す）。

### 重複排除の方針（同一画像を二重生成しない）

cmap は 415 コードポイント（v4.0-release）だが、フォント上は別グリフでも**絵文字サイズで描画が一致する字**
を含むため、素朴に全コードポイントを書き出すと同じ画像が別名で二重生成される。
SNS カスタム絵文字（Discord・Misskey）向けには同一画像の重複登録を避けたい。
本パイプラインは 2 段でこれを排除する:

1. **cmap 再マップの統合（`extract_glyphs.py`）** — 異なるコードポイントが同一グリフを
   指す場合、グリフ名でユニーク化して 1 枚だけ SVG 化し、統合した異体字は
   `docs/glyph_aliases.json` に検索エイリアスとして記録する。
   v3.1 以前はアクセント付きラテン 56 字（À Á Â … ø ù … Ÿ）が基底グリフ
   （A/E/I/O/U/Y/C/N とその小文字）への再マップだったためここで 56 件が統合されていたが、
   **v3.2-beta で全 56 字に実アウトラインが与えられ、統合件数は 0 になった**。
   現在の正規グリフは **409 字**（v4.0-release。機構自体は将来の再マップに備えて残す）。
2. **描画一致の統合（`generate_decal.py` → `dedupe_renders`）** — フォント上は別グリフ
   でも絵文字サイズで描画が完全一致する字は、出力 PNG を正規側 1 枚に統合する。
   **13 字が 9 グループへ統合され、絵文字は正味 396 字**となる。全スキーム×全サイズで
   バイト完全一致する場合のみ統合する安全側の判定。統合表は
   `docs/glyph_render_merges.json`。**ソース SVG（`src/glyphs/`）は 409 字を温存**し、
   各文字セットの独立性を保つ（統合は出力 PNG と絵文字登録のみ）。
   v3.3 のメトリクス基準クロップでは **advance 幅が異なる同形字は統合されない**
   （`C/С` `T/Т` `c/с` `x/х` `о` は幅が僅かに違い独立。字間まで含めた
   フォント設計に忠実な判定であり、配置が実測に依存しないため今後は安定する）。

   | 正規 | 統合される字 |
   | --- | --- |
   | `A` | `А`(キリル) `Α`(ギリシャ) |
   | `B` | `Β` `В` |
   | `E` | `Ε` `Е` |
   | `O` | `О` `Ο` |
   | `o` | `ο` |
   | `К`(キリル) | `Κ`(ギリシャ) |
   | `М`(キリル) | `Μ` |
   | `Н`(キリル) | `Η` |
   | `Χ`(ギリシャ) | `Х`(キリル) |

   キリルの同形字はラテン／ギリシャ側へ統合されるが、**トークン（`yua` など）と
   リテラル字（`А`）は正規側の検索エイリアスに残る**ため、型番検索での引きやすさは失われない。

| 段階                       | 対象         | v3.2-beta | v3.3-beta | v3.4-release | v4.0-beta / release |
| -------------------------- | ------------ | --------- | --------- | ------------ | --------- |
| cmap マッピング            | —            | 327       | 340       | 391          | 415       |
| 実グリフ                   | —            | 328       | 341       | 392          | 416       |
| SVG ソース（cmap再マップ統合後） | src/glyphs   | **321**   | **334**   | **385**      | **409**   |
| 絵文字 PNG（描画一致統合後）     | dist/glyphs_decal | **304** | **321** | **372**      | **396**   |
| 合成ローマ数字（13〜39 大小）    | dist/glyphs_roman | —     | —         | —            | **54**    |

> 上表はフォント本体（cmap 由来）の数。これとは別に、`0` `⁰` `₀` の別字形 3 字をバリアント OTF から
> 追加抽出するため、現行の `src/glyphs/` は **412 点**、絵文字 PNG は **399 点**／バリアントになる。

| 項目                 | 値                                        |
| -------------------- | ----------------------------------------- |
| フォント名           | PenchantManufacture (Regular)             |
| リリース             | v4.0-release (2026-09-10)                 |
| バージョン文字列     | Version 1.010 (Fontself Maker 3.6.12) ※beta から据え置き |
| Units per em         | 1000                                      |
| cap height / x-height | 661 / 462                                |
| 実インク上端 / 下端  | 793.0 / −198.2（帯 991.2 = 99.1% em）     |
| cmap マッピング数    | 415                                       |
| 実グリフ数           | 416                                       |

> v3.2-beta で懸案だった `name` テーブルの版数据え置きは v3.3-beta 以降
> 適切に繰り上げられている（v3.4-release は 1.009。`head.fontRevision` は
> 1.0 のままだが、パイプラインは版数を参照しないためビルドには影響しない）。

> フォントが更新されたら `python scripts/inspect_font.py` を再実行し、
> `docs/glyph_map.txt` で差分を確認すること。

---

## Misskey 文字列コンバーター（`aiscript/`）

`aiscript/penchant-string-converter.is` は、任意の文字列を登録済み工業デカール絵文字の
MFM へ変換する AiScript 1.2.1 ツール（Misskey Play / AiScript App / Scratchpad 用）。
導入手順と変換仕様は [docs/AISCRIPT_CONVERTER.md] を参照。

**このスクリプトはビルド成果物の一部として扱う。**収録字が変われば変換表も変わるため、
グリフを追加・改名したら必ず再生成してコミットすること。

| 区分 | 内容 | 扱い |
| --- | --- | --- |
| データ部 | `character_map` / `neutral_tokens` / `roman_ligatures` / `roman_max_length` / `variants` / `zero_styles` / `zero_numeral_tokens` | **自動生成**（手編集禁止） |
| ロジック部 | `@convert` 以降の UI・変換処理 | 手編集可 |

- 生成元（SSOT）: `dist/glyphs_decal/sumi/`（収録字の正）＋ `scripts/glyph_tokens.py`
  （字体トークン・後置タグ・バリアント名）＋ `docs/glyph_aliases.json` /
  `glyph_render_merges.json` / `glyph_romans.json` / `glyph_spacers.json`。
  `build_misskey_zip.py` と同じ収録判定を使うので、**zip に入る絵文字＝変換できる文字**。
- 生成コマンド: `python scripts/build.py --step aiscript`（`build.py` の全実行にも含まれる）。
- 統合済み異体字（描画一致のギリシャ同形・アクセント異体字）も、統合先トークンへの
  入力として登録される（例: `Α` → `ua`）。「同形は作らない」方針と整合する。
- スペーサはバリアント非依存のため `neutral_tokens` に載り、常に `{token}p`（`gapp` /
  `spcp`）へ変換される。半角スペース = `gap`、全角スペース = `spc`。
- 合成ローマ数字 13〜39 は `roman_ligatures` で最長一致。`ⅩⅢ` だけでなく `ⅩⅡⅠ`
  `ⅫⅠ` のような等価表記も同じ合成へ寄せる（大文字 `rom{値}` / 小文字 `lrom{値}`）。
- 変換できない文字は赤太字の MFM エラー行として出力に残す（黙って落とさない）。
- 前提サーバー: `https://radiann6631.xsns.jp`。別サーバーでは同名の絵文字一式
  （`_exported-dist/` の zip）が登録されていること。

---

## 権限・ライセンス（最優先）

- **著作権者**：RadianN_kswg / ラジアン（柏木主税）
- **ライセンス**：CC BY 4.0
- PenchantManufacture フォントのグリフは著作者の独自創作物。
  第三者フォント・商用グリフのグリフパスを流用することを **絶対に行わないこと**。
- すべての出力ファイルにクレジット属性を保持すること。
- `_original-fonts/` 内のファイルは **読み取り専用**。ビルドスクリプトから変更・削除禁止。

---

## ディレクトリ構成

姉妹プロジェクト **Secvier** のビルド構成（`dist/{カテゴリ}/{バリアント}/` ＋
`_exported-dist/` への Misskey 一括インポート zip）に揃えている。

```
PenchantManufacture_ImageAssets/
├── AGENTS.md                   ← 本ファイル（エージェント共通指示書）
├── CLAUDE.md                   ← Claude Code 互換入口（@AGENTS.md のみ）
├── .github/
│   └── copilot-instructions.md ← GitHub Copilot 向け補足
├── assets/
│   └── fonts/
│       ├── PenchantManufacture.otf ← ビルド参照フォント（_original-fontsのコピー）
│       └── PenchantManufacture-zero-numeral.otf ← `0` `⁰` `₀` の別字形だけを差し替えたバリアント OTF（同上）
├── aiscript/
│   └── penchant-string-converter.is ← Misskey用 文字列→デカールMFM コンバーター（対応表は自動生成）
├── src/
│   ├── glyphs/                 ← グリフ SVGソース 409字＋別字形3（アウトライン化済み、extract_glyphs.py 出力）
│   └── glyphs_roman/           ← 合成ローマ数字 SVGソース 54点（横長 viewBox、generate_roman.py 出力）
├── dist/
│   ├── glyphs/                 ← グリフ透過PNG（72px / 512px、装飾なし、export_png.py 出力）
│   ├── glyphs_decal/{variant}/       ← 工業デカール 幅可変PNG（Misskey向け・マスター）
│   ├── glyphs_decal_square/{variant}/ ← 工業デカール 正方形PNG（Discord向け）
│   │                               variant = sumi（既定）/ rust / hazard / patina / nickel
│   ├── glyphs_roman/{variant}/        ← 合成ローマ数字 幅可変PNG（Misskey専用・正方形版なし）
│   └── glyphs_spacer/                ← スペーサ 完全透過PNG（バリアント非依存・Misskey専用）
├── svg2png/
│   └── glyphs/                 ← SVG の単純PNG変換（装飾なし、ユーティリティ用途）
├── scripts/
│   ├── inspect_font.py         ← グリフ検査 → docs/glyph_map.txt
│   ├── extract_glyphs.py       ← フォントアウトライン → src/glyphs/ SVG（重複排除＋制作途中グリフ除外）
│   ├── export_png.py           ← SVG → PNG変換（dist/glyphs, svg2png/）
│   ├── generate_decal.py       ← 工業デカール生成（幅可変＋正方形、描画一致統合）
│   ├── generate_roman.py       ← 合成ローマ数字（13〜39）専用ビルド（カーニング適用組版）
│   ├── generate_spacers.py     ← スペーサ透過PNG生成（バリアント非依存、Pillowのみ）
│   ├── generate_aiscript.py    ← aiscript/*.is の対応表を再生成（収録字・命名様式のSSOTから）
│   ├── glyph_tokens.py         ← 字体トークン／後置タグ／サブカテゴリ 命名様式のSSOT
│   ├── build_misskey_zip.py    ← Misskey一括インポートzip生成 → _exported-dist/
│   ├── build_previews.py       ← README掲載画像生成 → docs/previews/{hero,glyphset}.png
│   └── build.py                ← 全ステップ一括ビルド
├── docs/
│   ├── previews/               ← README掲載用プレビュー画像（build_previews.py 生成）
│   ├── glyph_map.txt           ← inspect_font.py が自動生成
│   ├── glyph_aliases.json      ← 異体字→正規グリフ 対応表（extract_glyphs.py 生成）
│   ├── glyph_render_merges.json ← 描画一致グリフ 統合表（generate_decal.py 生成）
│   ├── glyph_romans.json       ← 合成ローマ数字 対応表（generate_roman.py 生成）
│   ├── glyph_spacers.json      ← スペーサ対応表（generate_spacers.py 生成）
│   ├── EMOJI_TECHCODE_SPEC.md   ← 絵文字 命名様式（確定）
│   ├── GLYPH_EXTENSION_PLAN.md  ← 追加グリフ計画（§0 スコープ／§6 実装フェーズが正）
│   ├── DIACRITIC_EXTENSION_PLAN.md ← アクセント記号 収録計画・配置帯規格
│   ├── DECAL_VARIANTS.md        ← 工業デカール バリアント仕様
│   └── AISCRIPT_CONVERTER.md    ← 文字列コンバーター 導入手順・変換仕様
├── _original-fonts/            ← 原本（読み取り専用、.gitignore対象）
├── _exported-dist/             ← エクスポートzip格納（.gitignore対象）
├── requirements.txt
├── .gitattributes
└── LICENSE
```

---

## ファイル命名規則

| 対象                        | 命名パターン                          | 例                                |
| --------------------------- | ------------------------------------- | --------------------------------- |
| グリフ SVG（src/glyphs）    | `char_{AGL名}_{コードポイント}.svg`   | `char_A_0041.svg`, `char_Alpha_0391.svg` |
| PNG出力（dist/glyphs）      | `{stem}_72.png` / `{stem}_512.png`    | `char_A_0041_512.png`             |
| 単純PNG変換（svg2png）      | `{stem}.png`                          | `char_A_0041.png`                 |

### 命名の要点

- ステムは `char_{AGL名}_{コードポイント16進4桁}` 形式。
- **AGL名**（Adobe Glyph List）を優先（`A`, `zero`, `exclam`, `Alpha`, `quoteleft` など）。
  AGL に無い場合はフォントのグリフ名、それも不適なら `uniXXXX` にフォールバック。
  AGL 名を持たない字は `glyph_tokens.GLYPH_NAME_OVERRIDES` で読める名に揃える
  （例 U+1E9E `ẞ` はフォント側 `uni1e9e` → `Germandbls`）。
- 末尾のコードポイントにより、case-insensitive な Windows でも大文字/小文字グリフ
  （例: `A` U+0041 と `a` U+0061、`Alpha` U+0391 と `alpha` U+03B1、
  `Germandbls` U+1E9E と `germandbls` U+00DF）が衝突しない。

> **絵文字名（`glyph_token`）は AGL 名フォールバックに頼らないこと。**
> フォールバックは AGL を小文字化するため、`Adieresis`(Ä) と `adieresis`(ä) が
> 同一トークンへ潰れ、Misskey の絵文字名が衝突する。ラテン拡張は
> `{u|l}{基底字}{記号2字}` の固定 4 字（`uadi` / `ladi`）で大小を分ける。
> 新しい字種を追加するときは `scripts/glyph_tokens.py` に必ずトークン定義を足す。

---

## 技術スタック

- **言語**: Python 3.11+
- **主要ライブラリ**:
  - `fontTools` — フォントグリフ解析・アウトライン抽出（`SVGPathPen`）、AGL名解決
  - `cairosvg` — SVG→PNG変換
  - `Pillow` — PNG後処理・保存
  - `click` — CLIインターフェース
  - `svgwrite` — SVGファイル生成補助（将来の合成SVG用）
- **フォントファイル**: `assets/fonts/PenchantManufacture.otf`
- **libcairo（OS 別の注意）**: `cairosvg` が使う libcairo は pip では入らない。
  - macOS（Homebrew）: `brew install cairo`。`/opt/homebrew/lib` は dyld の既定の探索先に無いため
    `DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib` を渡してから実行する。
  - Windows: libcairo の DLL（例: KiCad 同梱の `cairo-2.dll`）があるディレクトリを `PATH` に足す。

---

## ビルドフロー

```
PenchantManufacture.otf
  │
  ├─ [検査] scripts/inspect_font.py
  │         └─ docs/glyph_map.txt
  │
  ├─ [グリフ アウトライン抽出＋重複排除] scripts/extract_glyphs.py
  │         ├─ src/glyphs/char_*.svg  （正規409字＋別字形3、fontToolsのSVGPathPenで純粋パス）
  │         └─ docs/glyph_aliases.json（異体字→正規グリフ 対応表）
  │
  ├─ [単純PNG変換] scripts/export_png.py
  │         ├─ dist/glyphs/{stem}_72.png / {stem}_512.png
  │         └─ svg2png/glyphs/{stem}.png
  │
  ├─ [工業デカール生成＋描画一致統合] scripts/generate_decal.py
  │         ├─ dist/glyphs_decal/{variant}/{stem}_{512,128}.png        （幅可変・Misskey）
  │         ├─ dist/glyphs_decal_square/{variant}/{stem}_{512,128}.png （正方形・Discord）
  │         └─ docs/glyph_render_merges.json（描画一致グリフ 統合表）
  │
  ├─ [合成ローマ数字 13〜39] scripts/generate_roman.py  ※ フォントのカーニングを読む
  │         ├─ src/glyphs_roman/roman_{u|l}{13..39}.svg（カーニング適用の合成ソース）
  │         ├─ dist/glyphs_roman/{variant}/roman_*_{512,128}.png（幅可変・Misskey専用）
  │         └─ docs/glyph_romans.json（合成ローマ数字 対応表）
  │
  ├─ [スペーサ生成] scripts/generate_spacers.py  ※ decal の出力寸法を実測するため decal の後
  │         ├─ dist/glyphs_spacer/spacer_{spc,gap}_{512,128}.png（完全透過・バリアント非依存）
  │         └─ docs/glyph_spacers.json（スペーサ対応表）
  │
  ├─ [文字列コンバーター対応表] scripts/generate_aiscript.py  ※ 収録字が確定した後
  │         └─ aiscript/penchant-string-converter.is のデータ部を再生成
  │            （character_map / neutral_tokens / roman_ligatures / roman_max_length / variants / zero_styles / zero_numeral_tokens）
  │
  └─ [Misskey zip] scripts/build_misskey_zip.py
            └─ _exported-dist/penchant-misskey-{timestamp}.zip（meta.json付き）
```

一括実行は `python scripts/build.py`（全ステップ）。`--step` で個別指定。
ステップ順: inspect → extract → png → svg2png → decal → roman → spacer → aiscript → misskey_zip。

### ビルドコマンド早見表

```bash
pip install -r requirements.txt          # 初回セットアップ（numpy / scipy 含む）
python scripts/inspect_font.py           # フォント検査 → docs/glyph_map.txt
python scripts/extract_glyphs.py --dry-run   # 抽出対象の確認（生成なし）
python scripts/extract_glyphs.py         # グリフSVG抽出（重複排除＋制作途中グリフ除外）
python scripts/extract_glyphs.py --include-pending  # 制作途中グリフ（キリル）も抽出
python scripts/export_png.py             # src/glyphs/*.svg → dist/glyphs/, svg2png/
python scripts/generate_decal.py         # 工業デカール（幅可変＋正方形）＋描画一致統合
python scripts/generate_decal.py -v rust # 単一スキームのみ（統合はスキップ）
python scripts/generate_roman.py         # 合成ローマ数字 13〜39（カーニング適用組版＋デカール）
python scripts/generate_spacers.py       # スペーサ透過PNG（decal の後に実行）
python scripts/generate_aiscript.py      # AiScript コンバーターの対応表を再生成
python scripts/generate_aiscript.py --dry-run  # 差分の有無だけ確認
python scripts/build_misskey_zip.py      # Misskey一括インポートzip → _exported-dist/
python scripts/build_previews.py         # README掲載画像 → docs/previews/hero.png, glyphset.png
python scripts/build.py                  # 全ステップ一括
python scripts/build.py --dry-run        # 実行確認（ファイル生成なし）
python scripts/build.py --step decal     # 特定ステップのみ
python scripts/build.py --font "_original-fonts/.develop/penchant-manufacture_v3.1.0-develop/PenchantManufacture.otf"
```

> `generate_decal.py` の描画一致統合は、統合先グリフの PNG を**削除**して重複を消す。
> 読み取り専用マウント等で削除に失敗すると WARN が出るが、`build_misskey_zip.py` は
> `docs/glyph_render_merges.json` を見て消し残りを除外するため zip は正しく作られる。
> 消し残った PNG は次回の `generate_decal.py` 実行時に削除される。

> 実行環境（Pillow・zlib 等の版）が変わると、画素が同一でも PNG の圧縮バイト列が変わり、
> 全ステップ実行後に PNG が大量に modified になる（2026-09-11 に macOS で再ビルドした際は
> 9,517 点がすべて画素一致・バイト差分のみ）。字形やスキームを変えていないのに大量の差分が出たら
> 画素比較で確かめ、画素差分の無い PNG はコミットに含めない（`git restore` で戻す）。

### README掲載プレビューの更新（必須）

`docs/previews/` の画像は README の顔であり、**収録内容が変わったら必ず作り直す**。

| ファイル                     | 役割                                                     |
| ---------------------------- | -------------------------------------------------------- |
| `docs/previews/hero.png`     | README 冒頭バナー（各バリアント名を自身のデカールで綴る） |
| `docs/previews/glyphset.png` | 収録グリフ一覧（Unicodeブロック別・バリアント巡回）       |

- **更新トリガ**: グリフを追加・削除したとき、デカールのバリアントを増減したとき、
  フォントを差し替えて `dist/` を再生成したとき。
- **手順**: `python scripts/build_previews.py` を実行し、生成画像を目視確認して
  `dist/` の変更と**同じコミットに含める**（README とプレビューの乖離を残さない）。
- 新しい Unicode ブロックを収録したら `BLOCKS` に範囲を 1 行追加する。範囲の重複や
  未分類があると `group_by_block()` の assert で落ちるので、そこで気付ける。
- 見出しは Pillow 既定フォントで描画するため **ASCII のみ**（日本語は豆腐になる）。

### SNS カスタム絵文字 登録の前提

- **Misskey**: `_exported-dist/penchant-misskey-*.zip` を管理画面から一括インポート。
  非正方形の絵文字をそのまま扱えるため **幅可変版**（字面本来の比率）を収録する。
  meta.json のカテゴリは `PenchantManufacture/工業デカール_{和名}/{字種}`、
  各絵文字に基底文字・異体字（ギリシャ同形など）・バリアント名を alias 付与。
  収録点数は **（396字 ＋ `0` `⁰` `₀` の別字形 3）× 5バリアント ＋ 合成ローマ数字54点 × 5バリアント
  ＋ スペーサ2 = 2267点**（v4.0-release ＋ 別字形。別字形を除くと v4.0-beta と同じ 2252 点）。
  字種サブカテゴリに v3.2-beta で **ラテン拡張大文字 / ラテン拡張小文字**、
  v3.3-beta で **数式記号**（科学・数式13字＋`×` `÷`）、
  v3.4-release で **論理記号 / 参照記号 / 通貨**、
  v4.0-beta で **ローマ数字**（単独24字＋合成54点。大小をカテゴリで分けない）を追加
  （数式演算子18字は既存の「数式記号」へ、可読補助6字は「記号ほか」へ併合）。
- **Discord**: 絵文字は正方形スロットで表示されるため **正方形版**
  （`dist/glyphs_decal_square/{variant}/*_128.png`）を個別アップロードする。
  1 ファイル 256KB 以下（本出力は全て充足）。
  **合成ローマ数字 13〜39 は Misskey 専用**（横長字面が正方形パディングで
  小さくなりすぎるため）。Discord へはローマ数字の単独グリフ24字のみ登録する。
- **スペーサ（`spcp` 全角 / `gapp` 半角）は Misskey 専用**。バリアント非依存の完全透過PNGで、
  幅可変表示が効く Misskey でのみ余白幅の差が意味を持つ。Discord は正方形パディングで
  両者が同一画像に潰れるため対象外（正方形版を生成しない）。詳細は
  [GLYPH_EXTENSION_PLAN.md](docs/GLYPH_EXTENSION_PLAN.md) §3。

---

## SVG制作仕様

- **viewBox**: `0 0 512 512`（正方形）
- **背景**: 透過（alpha）
- **カラーモード**: sRGB
- **フォント依存の排除**:
  - `src/glyphs/` の SVG は `extract_glyphs.py` が生成するアウトライン化済みパス。
    外部フォント参照を一切持たない（`<path d="...">` のみ）。
- **PNG出力サイズ**: 72px（標準絵文字）/ 512px（高解像度）
- 出力は `scripts/build.py` / `scripts/export_png.py` 経由で `dist/` `svg2png/` に配置すること。

---

## Pythonコーディング規則

- スタイル: PEP 8 準拠
- 型ヒント: 全関数に付与（`from __future__ import annotations`）
- docstring: Google スタイル（日本語可）
- エラーハンドリング: フォント読み込み・SVG変換は必要に応じて `try/except` でラップ

```python
from __future__ import annotations
from pathlib import Path

def render_glyph(char: str, output: Path, size: int = 512) -> None:
    """指定文字のグリフをPNGとして書き出す。

    Args:
        char: レンダリングする文字（PenchantManufacture フォントのグリフ）
        output: 出力PNGパス
        size: 出力サイズ（px）
    """
    ...
```

---

## コミットメッセージ規約

```
<type>(<scope>): <subject>
```

- **type**: `feat` `fix` `build` `docs` `chore` `style`
- **scope**: `glyphs` `scripts` `assets` `docs`
- **言語**: 日本語・英語いずれも可（混在可）

例:

```
feat(glyphs): add outlined SVG extraction for full cmap
build(scripts): add extract_glyphs.py with AGL-based safe naming
docs: add AGENTS.md / CLAUDE.md for PenchantManufacture setup
```

---

## 絶対に行わないこと（全エージェント共通）

- `_original-fonts/` 内ファイルの変更・削除
- PenchantManufacture 以外の商用フォント・第三者フォントのグリフパス流用
- `dist/` `svg2png/` への直接ファイル配置（スクリプト経由のみ）
- `aiscript/*.is` の**データ部**（`let character_map` 〜 `let zero_numeral_tokens`）の手編集
  （`scripts/generate_aiscript.py` の出力のみ。UI・変換ロジックは手編集してよい）
- ライセンス表記（CC BY 4.0 / 著作者名）の削除・改ざん
- `assets/fonts/PenchantManufacture.otf` の上書き（差し替えはコミット履歴を残すこと）

---

## 作業開始時の共通チェック

- `docs/glyph_map.txt` を読んで利用可能グリフを把握してから作業すること
  （未生成の場合は `python scripts/inspect_font.py` を実行）
- Python依存の追加は `requirements.txt` に記録し、インストール手順も更新すること
- テスト実行: `python scripts/build.py --dry-run`
  （`aiscript` ステップが「変更なし」でなければ、対応表の再生成漏れ）
- `dist/` を更新したら `python scripts/build_previews.py` でプレビューを作り直し、
  同じコミットに含めること（→ [README掲載プレビューの更新](#readme掲載プレビューの更新必須)）
