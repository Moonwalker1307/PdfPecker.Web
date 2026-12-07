# Fonts {changed 1.24.0}

Register TrueType or OpenType fonts and use them by name in CSS. Only the glyphs a document uses are embedded, and
text can use any Unicode character the fonts have (Greek, Cyrillic, Central European, CJK, ...):

```csharp
var options = new PdfOptions();
options.Fonts.AddFile("fonts/OpenSans-Regular.ttf")
             .AddFile("fonts/OpenSans-Bold.ttf");             // family, weight and style are read from the files
options.Fonts.Add(bytes, familyName: "sans-serif");           // or override a generic family
options.Fonts.AddDirectory(@"C:\Windows\Fonts");               // read once, loaded only when used
byte[] pdf = HtmlToPdf.Convert("<p style=\"font-family: 'Open Sans'\">Łódź, Ελλάδα, Москва</p>", options);
```

## @font-face {changed 1.23.0}

Documents can bring their own fonts with `@font-face` (files, `data:` URIs or `ResourceResolver` URLs; `local()`
refers to registered fonts):

```css
@font-face { font-family: Brand; src: url(fonts/brand.woff2) format("woff2"); font-weight: 400; }
@font-face { font-family: Brand; src: url(fonts/brand-bold.ttf); font-weight: 700; unicode-range: U+0000-024F; }
```

A `FontCollection` can be shared between options and parallel conversions. Formats: `.ttf`, `.otf`, `.ttc`
collections, WOFF and WOFF2 (including WOFF2 collections; decoded with .NET's built-in Brotli). Fonts are matched like browsers do: by family, then style, then the nearest
weight; a missing bold or italic face is synthesized. With the `font-stretch` descriptor (a keyword, a percentage or a
range such as `75% 100%`), faces of one family are matched by width first, as in browsers, and a variable font's
`wdth` axis is kept within the declared range. `font-display` is accepted and ignored, since nothing loads
progressively. `size-adjust`, `ascent-override`, `descent-override` and `line-gap-override` work as in Chrome, so a
fallback face sized to match a web font keeps the web font's size and line height: `size-adjust` scales the face's
widths, kerning and metrics, and the overrides replace its line metrics. A character that the chosen font lacks is drawn with the next
font in the `font-family` list that has it, then the standard font, then any other registered font.

## Variable fonts {new 1.8.0}

Variable fonts (one file with a weight, width, slant or other axis, with TrueType or CFF2 outlines) work with the
usual CSS properties. PdfPecker builds a static instance of the font, with its kerning, for each combination a
document uses and embeds a subset of it, so bold text uses the font's real bold rather than a synthesized one:

```css
@font-face { font-family: Inter; src: url(fonts/InterVariable.ttf); }    /* covers all of the font's weights */
h1 { font-family: Inter; font-weight: 750; }
.narrow { font-stretch: 75%; }                                           /* the wdth axis */
em { font-style: italic; }                                               /* the ital axis, or slnt */
.custom { font-variation-settings: "wght" 650, "GRAD" 50; }              /* any axis, overrides the rest */
```

A variable `@font-face` without `font-weight` covers the font's whole weight range, and so does a variable font
added through `options.Fonts`. A face declared with a single weight (`font-weight: 400`) stays at that weight, and
bold is synthesized as for any other font. The optical size axis (`opsz`) follows the font size unless
`font-optical-sizing: none` is set. CFF2 fonts are embedded as ordinary CFF fonts, since few PDF readers can draw
CFF2.

## OpenType features {changed 1.25.0}

`font-variant-numeric` and `font-feature-settings` turn on a font's optional glyphs, as in a browser. Tabular figures
line up amounts in a column:

```css
td.amount { font-variant-numeric: tabular-nums; }          /* every digit the same width */
.oldstyle { font-variant-numeric: oldstyle-nums slashed-zero; }
.alt { font-feature-settings: "ss01", "salt" 2; }           /* stylistic set 1, the second alternate */
```

Features that swap one glyph for another (`tnum`, `pnum`, `lnum`, `onum`, `zero`, `ss01` to `ss20`, `salt`, `case`
and the like) are applied; the font must have them. Fractions with `font-variant-numeric: diagonal-fractions` or
`font-feature-settings: "frac"` are formed as Chrome forms them: the font's contextual rules turn `1/2` and `11/16`
into fractions and leave `a/b` as it is, and `tabular-nums` used with them does not widen the fraction's digits.
Text copied from the PDF keeps the original characters.

Contextual alternates and ligatures (`calt`, `clig`, `rclt`) are on by default, as Chrome applies them, so fonts such
as Inter and Fira Code draw their arrows and programming ligatures; `font-feature-settings: "calt" 0` or
`font-variant-ligatures: no-contextual` turns them off.

`font-variant-alternates` turns on `historical-forms` and the stylistic sets, character variants and stylistic, swash,
ornament and annotation alternates that an `@font-feature-values` rule names for a family, as in Chrome.
`font-feature-settings` wins over it.

```css
@font-feature-values Inter { @styleset { open-digits: 1; } @character-variant { alt-a: 1; } }
h1 { font-family: Inter; font-variant-alternates: styleset(open-digits) character-variant(alt-a); }
```

## Colour fonts {changed 1.26.0}

Text in a COLR colour font, version 0 or 1, such as Noto Color Emoji or Nabla, prints in colour the way Chrome prints
it: layers, gradients (also sweep gradients), blend and composite modes, clip boxes and variable colour fonts at the
font's instance, with the palette's colours and the text colour where the font asks for it. The text stays text, so it
can be selected, searched and copied, and colour fonts pass every PDF/A and PDF/UA profile. Emoji sequences join as in
Chrome: skin tones, flags, zero width joiner sequences and subdivision flags. When `unicode-range` splits a font into
parts, as Google Fonts serves Noto Color Emoji, each emoji is drawn with the part that has all of it. Characters with
both a text and an emoji form, such as ❤, ✈ and ©, take the form `font-variant-emoji` (`emoji`, `text` or `unicode`)
or a variation selector after them (U+FE0F for emoji, U+FE0E for text) asks for, as in Chrome.

```csharp
var options = new PdfOptions();
options.Fonts.AddFile("fonts/NotoColorEmoji-Regular.ttf");     // family "Noto Color Emoji"
var pdf = HtmlToPdf.Convert("<p style='font-family: sans-serif, \"Noto Color Emoji\"'>Ready 🚀 👍🏽</p>", options);
```

`font-palette` picks another of the font's palettes: `light` or `dark` from the palette types the font gives them, or a
palette of your own from an `@font-palette-values` rule, which starts from a `base-palette` and changes colours with
`override-colors`, as in Chrome.

```css
@font-palette-values --brand { font-family: Nabla; base-palette: 2; override-colors: 0 #0b5fff, 1 #ffb000; }
.logo { font-family: Nabla; font-palette: --brand; }
```

## Font properties {new 1.17.0}

- `font-kerning: none` turns kerning off (so does `font-feature-settings: "kern" 0`), for the standard fonts too.
- `font-synthesis: none` (or the longhands `font-synthesis-weight`, `-style` and `-small-caps`) stops the made-up bold
  and italic for an `@font-face` family that has only a regular face, as in Chrome.
- `font-size-adjust` (a number, `from-font`, or `ex-height`, `cap-height`, `ch-width`, `ic-width` or `ic-height` with a
  number) draws text in the size that gives the first font of the family that proportion, so a fallback font with
  small letters does not look smaller; `em` units and `line-height` numbers keep the computed size.
- `font-variant-position: sub | super` uses the font's own `subs` and `sups` glyphs; a font without them is unchanged,
  as in Chrome.
- `font-variant-east-asian` (`jis78` to `jis04`, `simplified`, `traditional`, `full-width`, `proportional-width`,
  `ruby`) picks the font's alternate CJK glyphs.
- `font-variant-caps: small-caps` and `all-small-caps` use the font's own `smcp` and `c2sc` glyphs when it has them, and
  otherwise scaled capitals, unless `font-synthesis` turns that off.

## Standard fonts

Text without a registered font uses the standard PDF fonts (Helvetica, Times, Courier), which viewers supply
themselves, so files stay small but are limited to Western European characters. Set `EmbedStandardFonts = true` to
embed the bundled Liberation fonts in their place instead: they have the same widths, so the layout does not change,
the text looks the same in every viewer, and any character they cover (Latin, Greek, Cyrillic, ...) works. PDF/A
always does this. It adds a subset of each font used to the file (typically 10-25 KB per font).

## Fonts read when needed {new 1.24.0}

`AddDeferred` registers a face by its family, weight, style and the characters it has, and reads the file only when a
document uses it: when CSS names the family, or when text has a character that the fonts before it lack and that its
`unicode-range` includes. Large fonts such as Noto CJK then cost no time or memory in documents that do not need them.

```csharp
options.Fonts.AddDeferred("Noto Sans CJK SC", () => File.ReadAllBytes("NotoSansCJK-Regular.ttc"),
                          unicodeRange: "U+3000-9FFF, U+FF00-FFEF", faceIndex: 2);
```

The loader is called at most once per face, and faces whose loaders return the same array share one parsed font, so a
collection registered face by face is read and embedded once. A loader that throws an `IOException` or returns data
that is not a font leaves the face out. Fallback skips any family whose ranges cannot draw a character, so a document
in Latin script never opens the CJK file.

## Missing fonts and characters {changed 1.18.0}

A family that no font provides falls back silently, like in a browser. To notice, set `MissingFont`: it is called
once per conversion for each family that had to be substituted, and throwing from it fails the conversion. To use the
fonts installed on the machine for families you have not registered, set `UseSystemFonts = true` (off by default, so
the output does not depend on the machine):

```csharp
options.MissingFont = family => logger.LogWarning("Font {Family} is not available", family);
options.UseSystemFonts = true;   // looks in C:\Windows\Fonts, /Library/Fonts, /usr/share/fonts, ...
```

A character that none of the document's fonts has falls back to fonts built into PdfPecker, as a browser falls
back to the system's fonts: Central European, Greek and Cyrillic letters are drawn with the bundled Liberation font
that matches the standard font (so they no longer turn into `?` when the standard fonts are not embedded), and arrows,
check marks, stars, dingbats, math and technical symbols, enclosed numbers, box drawing and geometric shapes with
PdfPecker Symbols, a 1,424-character subset of DejaVu Sans. Only the characters used are embedded, and a document
that needs no fallback is written exactly as before.

A character that no font has, the built-in ones included, is drawn as an empty box (blank space in PDF/A). `MissingCharacter` is called
once for each such character before anything is written, so a test can make sure a template's fonts cover its data:

```csharp
options.MissingCharacter = ch => throw new InvalidOperationException($"No font has U+{char.ConvertToUtf32(ch, 0):X4}");
```

## How fonts are embedded {changed 1.24.0}

Registered and `@font-face` TrueType/OpenType fonts are embedded as subsets (Type0/CIDFontType2 for
TrueType outlines, CIDFontType0 with an OpenType program for CFF outlines) with a ToUnicode map, so text can be
searched and copied. A font's Unicode characters are read from any of its cmap tables (formats 0, 2, 4, 6, 10, 12 and
13), so a font whose only Unicode cmap is format 10 or 13, as last-resort fonts have, works too. Without them, the PDF standard fonts are used: `font-family` maps to Helvetica (sans-serif,
Arial, Verdana, ...), Times (serif, Georgia, ...) or Courier (monospace, Consolas, ...), each in regular, bold,
italic and bold italic. With `EmbedStandardFonts` or PDF/A, these are replaced by embedded subsets of the bundled,
metric-compatible Liberation Sans, Serif and Mono.

Subsets of large CFF fonts such as Noto CJK are small: a few Chinese characters in Noto Sans SC embed about 133 KB
(1.93 MB in 1.23.0). A font's Unicode variation sequences (cmap format 14) draw the variant glyphs
that variation selectors ask for.
