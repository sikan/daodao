# Font assets

The site self-hosts enough font coverage for both reading schemes to render
all current text without an unplanned system-font fallback. The alternate
scheme may still prefer Apple’s local Songti SC for Chinese by design. The
typography schemes use planned-coverage WOFF2 subsets in this directory; their
larger upstream I.MingCP, EB Garamond, Noto Serif, and Noto Serif CJK source
files are intentionally not committed.

## Reading fonts

### Daodao Ming Regular

`daodao-ming-regular.woff2` is a planned-coverage subset derived from
I.MingCP 8.10. I.MingCP uses centered full-width punctuation and is published
under the IPA Font License Agreement v1.0.

- Upstream project: <https://github.com/ichitenfont/I.Ming>
- Pinned source commit: `55fcbf7ffeee83046a94a087bfa88841358e09de`
- Original file: `8.10/I.MingCP-8.10.ttf`
- Pinned download: <https://raw.githubusercontent.com/ichitenfont/I.Ming/55fcbf7ffeee83046a94a087bfa88841358e09de/8.10/I.MingCP-8.10.ttf>
- Original SHA-256: `1c411a2e97b65c26aaa01707bbe06919569fcd7683c8bb5db114a96264710458`
- License: `I.MingCP-IPA-FONT-LICENSE.md` (official Japanese/English text)
- Official Chinese translation: `LICENSE_CHI.md`

Subsetting creates a Derived Program under the IPA Font License. The derived
program therefore uses the distinct family name `Daodao Ming`, the distinct
PostScript name `DaodaoMing-Regular`, and a filename that does not contain the
upstream font name.

To replace the derived font with the Original Program, download the pinned
`I.MingCP-8.10.ttf`, copy it into this directory without modifying or renaming
it, and change the `Daodao Ming` `@font-face` source in `style.css` to:

```css
src: url("./assets/fonts/I.MingCP-8.10.ttf") format("truetype");
```

The CSS family descriptor may remain `Daodao Ming`; it is an application alias
and does not modify the Original Program. Keep the IPA license alongside the
font when redistributing it.

### Daodao Garamond Regular

`daodao-garamond-roman.woff2` is a Latin-focused subset of the EB Garamond
1.003 variable roman font. It retains the 400–800 weight axis and is published
under the SIL Open Font License 1.1. In addition to the fixed Latin ranges, the
subset deliberately includes `π` (U+03C0), `→` (U+2192), and the mathematical
minus `−` (U+2212), which are present in the pinned upstream font and used by
the current reading text.

- Upstream project: <https://github.com/octaviopardo/EBGaramond12>
- Distribution source: <https://github.com/google/fonts/tree/main/ofl/ebgaramond>
- Pinned distribution commit: `f8c1d3d6cc75e30d77130bdcbfbff27e3b6233fe`
- Original file: `EBGaramond[wght].ttf`
- Pinned download: <https://raw.githubusercontent.com/google/fonts/f8c1d3d6cc75e30d77130bdcbfbff27e3b6233fe/ofl/ebgaramond/EBGaramond%5Bwght%5D.ttf>
- Original SHA-256: `ef9512f92f6d579e5dc75af59a5a4b1b8b47d2eda89e00b954d44520e5369027`
- License: `EB-Garamond-OFL.txt`

### Daodao Serif Supplement Light

`daodao-serif-supplement.woff2` is a deliberately tiny supplement derived
from the same pinned Noto Serif CJK SC 2.003 Light source documented below. It
contains exactly five codepoints:

- `ǐ` (U+01D0)
- `π` (U+03C0)
- `→` (U+2192)
- `⇌` (U+21CC)
- `└` (U+2514)

The default scheme reaches this face only for characters not supplied by
Daodao Garamond or Daodao Ming. The alternate scheme also uses it before any
local system font. The mathematical minus is intentionally absent: it is
already covered by both Daodao Garamond and the legacy Noto Serif 300 face.

The swimming-record structure marker is a deliberate local exception to the
general reading stack. Its isolated `└` span explicitly prefers the locally
installed Georgia face for the reviewed shape, then falls back directly to
Daodao Serif Supplement. U+2514 remains in this self-hosted supplement and in
the coverage manifest so platforms without Georgia still render the marker
without an unplanned system fallback. This exception does not affect the
surrounding training text or any other symbol.

The supplement uses the internal family name `Daodao Serif Supplement` and
PostScript name `DaodaoSerifSupplement-Light`. It is covered by `OFL.txt`.

### Daodao Noto Serif Latin Supplement Light

`daodao-noto-serif-latin-supplement.woff2` closes seven Latin Extended-A
gaps in the legacy Noto Serif 300 asset used by the alternate `noto-system`
scheme. It contains exactly:

- `ā` (U+0101)
- `ă` (U+0103)
- `ą` (U+0105)
- `ć` (U+0107)
- `ċ` (U+010B)
- `č` (U+010D)
- `ǎ` (U+01CE)

The source is the complete official Noto Serif 2.015 variable font from the
same pinned Google Fonts distribution commit used for EB Garamond. The build
fixes the `wght` axis at 300 and the `wdth` axis at 100 before subsetting, so
the supplement matches the version, weight, and normal width of the tracked
legacy Noto Serif 300 face. The default `iming-garamond` scheme does not use
this supplement because Daodao Garamond already covers all seven codepoints.

- Upstream project: <https://github.com/notofonts/latin-greek-cyrillic>
- Distribution source: <https://github.com/google/fonts/tree/main/ofl/notoserif>
- Version: Noto Serif 2.015
- Pinned distribution commit: `f8c1d3d6cc75e30d77130bdcbfbff27e3b6233fe`
- Original file: `NotoSerif[wdth,wght].ttf`
- Pinned download: <https://raw.githubusercontent.com/google/fonts/f8c1d3d6cc75e30d77130bdcbfbff27e3b6233fe/ofl/notoserif/NotoSerif%5Bwdth%2Cwght%5D.ttf>
- Original SHA-256: `4d8e6761424656867019081a1a01336f3cb086982682698714054fc33f782713`
- License: `OFL.txt`

The subset uses the internal family name
`Daodao Noto Serif Latin Supplement` and PostScript name
`DaodaoNotoSerifLatinSupplement-Light`.

## UI font

`noto-sans-400.ttf` contains the Latin UI face used by the ordering controls
and year rail. It is covered by `OFL.txt` (Noto Project Authors, OFL 1.1).

## Legacy reading fonts

The five `noto-serif-*.ttf` files preserve the site's earlier Latin reading
family for the `noto-system` typography scheme. These files are covered by
`OFL.txt`.

### Daodao Noto Serif SC Light

`daodao-noto-serif-sc-light.woff2` is a planned-coverage Chinese subset of
Noto Serif CJK SC 2.003 Light. It supplies the CJK glyphs missing from the
legacy Latin-only Noto Serif files, so the alternate scheme remains serif on
iOS and other platforms without relying on locally installed fonts.

- Upstream project: <https://github.com/notofonts/noto-cjk>
- Version: Noto Serif CJK 2.003
- Pinned source commit: `f8d157532fbfaeda587e826d4cd5b21a49186f7c`
- Original file: `Serif/OTF/SimplifiedChinese/NotoSerifCJKsc-Light.otf`
- Pinned download: <https://raw.githubusercontent.com/notofonts/noto-cjk/f8d157532fbfaeda587e826d4cd5b21a49186f7c/Serif/OTF/SimplifiedChinese/NotoSerifCJKsc-Light.otf>
- Original SHA-256: `7da07efb309a89b156090848aab55d9dc57f15b08387b51184b08b89501a382c`
- License: `OFL.txt`

The subset uses the distinct internal family name `Daodao Noto Serif SC` and
PostScript name `DaodaoNotoSerifSC-Light`.

The alternate typography scheme first asks Apple platforms for their locally
installed `Songti SC Light` (`STSongti-SC-Light`) to reproduce the original
macOS rendering without redistributing an Apple system font. This self-hosted
Noto Serif CJK subset remains the serif fallback for platforms where Songti SC
is unavailable; that fallback retains its own lighter ink compensation.

## Rebuilding the subsets

Install the pinned tooling in an isolated Python environment:

```sh
python -m pip install -r scripts/requirements-fonts.txt
```

Download the four pinned source files above, then run from the repository
root:

```sh
python scripts/build-fonts.py \
  --iming /path/to/I.MingCP-8.10.ttf \
  --garamond '/path/to/EBGaramond[wght].ttf' \
  --noto-serif-latin '/path/to/NotoSerif[wdth,wght].ttf' \
  --noto-serif-cjk /path/to/NotoSerifCJKsc-Light.otf
```

The script validates the upstream source hashes, renames the derived fonts,
writes deterministic WOFF2 subsets, and updates
`scripts/font-subset-manifest.json`. Font files are staged first, and every
expected reference is validated before the generated files, manifest, or
content-hash query strings are replaced. Before replacement, it also requires
every generated cmap to equal its configured set and both reading schemes to
cover all current reading codepoints. The generated files are Daodao Ming,
Daodao Garamond, Daodao Noto Serif SC, Daodao Serif Supplement, and Daodao
Noto Serif Latin Supplement; the tracked legacy Noto Serif 300 file is hashed
and inventoried but not rebuilt.

The normal site build checks the manifest against all current diary,
swimming-record, and interface text. The two Chinese subsets exactly match a
reviewed, monotonic coverage set: all previously covered CJK codepoints plus
all 6,500 first- and second-level characters from the Table of General
Standard Chinese Characters. The numbered source lists are stored in
`scripts/tongyong-guifan-hanzi-level-1.txt` and
`scripts/tongyong-guifan-hanzi-level-2.txt`; their sequence ranges, entry
counts, uniqueness, unified-ideograph ranges, cross-level uniqueness, and
SHA-256 hashes are validated. Each reading scheme's self-hosted font union
must still cover every current reading codepoint. A first- or second-level Han
character can therefore be added to the text without rebuilding the fonts,
while a new character that would cause an unreviewed system-font fallback
still stops the build instead of silently changing the rendering.
