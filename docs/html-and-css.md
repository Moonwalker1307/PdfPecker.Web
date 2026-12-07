# HTML and CSS support

PdfPecker lays out HTML and CSS the way Chrome prints it. Anything not listed here should be assumed missing; the
known gaps are listed under [Limitations](/docs/limitations/), and [CSS support](/docs/css-support/) marks every CSS
property, selector and unit as supported or not.

## HTML {changed 1.26.0}

The common document elements: headings, paragraphs, `div`/`section`-style blocks, `span`, `a` (external links
and `#id` links inside the document), `b`/`strong`, `i`/`em`, `u`, `s`, `sub`, `sup`, `small`, `big`, `mark`, `code`,
`pre`, `blockquote`, `hr`, `br`, `ul`/`ol`/`li` (nested, with `start`, `value`, `type` and `reversed`), `dl`, `table` (with `thead`,
`tbody`, `tfoot`, `caption`, `colspan`, `rowspan`, `col width`), `img` (with `srcset` and `sizes`), `<picture>` and
`<source>`, pictures in `<embed>` and `<object>` (see [Images](#images)), inline `<svg>`, `<details>` and `<summary>`
(with the disclosure triangle; a closed `details` shows only its summary), and `<progress>` and `<meter>` drawn as
Chrome draws them (meter colours from `low`, `high` and `optimum`; a `progress` without a value shows Chrome's short
indeterminate bar), [form controls](#form-controls) as Chrome prints them, `<iframe srcdoc>` and `<video poster>` (see
[Frames and video](#frames-and-video)), and `<math>` formulas (see [MathML](#mathml)). Legacy attributes work as in browsers: `align`,
`valign`, `bgcolor`, `width`, `height`, `border`, `cellpadding`, `cellspacing`, `<font>`, `<center>`, `img align=left|right`
(a float, with `hspace` and `vspace`), `table bordercolor` and `rules`, and `align=center` on a `div` or cell, which
centres a nested table as e-mail templates expect, `<br clear=all>` (and `left`, `right`, `both`), which starts the
next line below the floats, and `<hr size>`, `color` and `noshade`; the default `<hr>` has Chrome's shaded grey edges. The `dir` attribute
(`ltr`, `rtl` and `auto`), `<bdi>` and `<bdo>` set the text direction. The parser is forgiving
about unclosed and misnested tags, the way browsers are (a stray `</p>` makes an empty paragraph, as in Chrome), and a document that leaves out `html`, `head` or `body` gets
them, as in a browser: head content (`title`, `meta`, `link`, `style`) goes into the head and the first other tag or
text starts the body, so `body { ... }`, `html { ... }` and `:root` rules apply to a fragment too. A body the document
leaves out has no default margin, so fragment templates keep their layout; a `<body>` tag brings the usual 8px, as in
Chrome. A page with a doctype such as `<!DOCTYPE html>` is in standards mode, as in a browser, so a length without a
unit (`width: 200`) is ignored and an earlier declaration wins (a shorthand with such a part is dropped whole, as in
Chrome); pages without a doctype read it as pixels. Without a doctype, line heights also follow Chrome's quirks mode: a
line of small `<font>` text, or an image alone in a table cell, is only as tall as its content. The old `<body>`
attributes `topmargin`, `leftmargin`, `marginheight` and `marginwidth` set the page margins, as in Chrome.

Markdown is converted to this HTML first; see [Markdown](/docs/markdown/).

## CSS {changed 1.23.0}

`<style>` blocks, `<link rel="stylesheet">`, `@import` (with `layer()`, `supports()` and media queries; a relative URL
is relative to the importing stylesheet; stylesheets in `data:` URLs are read from the URL itself), inline `style` attributes, `@media` (media queries level 4:
`print`, `width`/`height`, `aspect-ratio` and `orientation` of the page area, ranges such as `(400px <= width <= 800px)`, `and`, `or`,
`not`; the other features answer as a printer does: `prefers-color-scheme: light`, `hover` and `pointer: none`,
`scripting: none`, `overflow-block: paged`, and `resolution`, `color` and `color-gamut: srgb`), `@supports` (property tests, `selector()`, `and`/`or`/`not`), `@layer` cascade layers, CSS nesting (`&`),
`@property` (initial values and inheritance of registered custom properties; a rule whose `syntax` or `initial-value`
is invalid is ignored, as in Chrome), `@scope` (see [Scoped styles](#scoped-styles)), `@container` (see
[Container queries](#container-queries)) and `@page` (see [Paged media](/docs/paged-media/)). Selectors: type, `.class`, `#id`, `*`, attribute selectors (`[a]`, `=`, `~=`, `|=`,
`^=`, `$=`, `*=`, with `i`/`s` flags), descendant, `>`, `+`, `~`, `:first-child`, `:last-child`, `:only-child`,
`:nth-child()` and `:nth-last-child()` (incl. `of S`), `:first-of-type`, `:last-of-type`, `:only-of-type`,
`:nth-of-type()`, `:nth-last-of-type()`, `:not()`, `:is()`, `:where()` and `:has()` (all with lists of complex
selectors, such as `:is(nav > a, .menu li)`, nested to any sensible depth; `:is()` and `:where()` skip entries they do
not understand), `:root`, `:link`, `:empty`, `:lang()`, `:dir(ltr|rtl)` (from the `dir` attribute, `auto` by the
first strong character; the `direction` property does not count, as in browsers), form states (`:checked`,
`:disabled`, `:enabled`, `:required`, `:optional`, `:read-only`, `:placeholder-shown` and the like; `:valid` and
`:invalid` check a field's `required`, `pattern`, `min`, `max`, `step` and the `email` and `url` types as Chrome does
for a page nobody has typed into, `:in-range` and `:out-of-range` compare number, range and date inputs with their
`min` and `max` as Chrome does, and `:open` matches `details` and `dialog` with the `open` attribute), `::before`,
`::after`, `::marker`, `::first-letter` (drop caps, floated or with [`initial-letter`](#drop-caps)), `::first-line` (with a background) and
`::placeholder` (also `::-webkit-input-placeholder`) on text fields and textareas, with specificity and `!important`
handled as in browsers. As when Chrome prints, interaction states such as `:hover`, `:focus` and `:target` never match,
and neither does `:indeterminate`. The CSS-wide keywords `inherit`, `initial`, `unset`, `revert` and `revert-layer`
work on every property, shorthands included (`border: inherit`), and `all` resets everything but `direction` and
`unicode-bidi`. Escapes in selectors and attribute values (`.\31 0`, `[class=second\ two]`) resolve as CSS syntax
says, and broken rules and declarations are skipped the way browsers skip them. The old `-webkit-` names that Chrome
still accepts (`-webkit-transform`, `-webkit-border-radius`, `-webkit-flex` and the like) stand for their standard
property, `display: -webkit-box` lays out as the old flexbox with `-webkit-box-orient`, `-pack`, `-align` and `-flex`,
and `-webkit-linear-gradient()`, `-webkit-radial-gradient()` and `-webkit-gradient()` draw as gradients.

## CSS properties {changed 1.24.0}

| Area | Properties |
| --- | --- |
| Box model | `display` (block, inline, inline-block, flow-root, flex, inline-flex, grid, inline-grid, list-item, none, the two-value forms such as `block flex`, `-webkit-box`, [CSS tables on any element](#tables), and [`contents`](#display-contents)), `margin`, `padding` (also the logical `margin-inline`/`-block` and `padding-inline`/`-block` properties and their `-start`/`-end` longhands, which follow `direction` and `writing-mode`; auto margins on an inline-block count as 0, as in Chrome), `border` (solid, dashed, dotted, double, groove, ridge, inset, outset, with dashes, dots, corners and 3D shades as
Chrome draws them, and sides of different colours meeting in mitred corners; also the logical `border-inline`, `border-block`, their `-start`/`-end`, `-width`, `-style` and `-color` forms and the logical radii such as `border-start-end-radius`, placed by `direction` and `writing-mode`), `border-image` (images, SVG files and gradients, with `-slice` incl. `fill`, `-width`, `-outset` and `-repeat`: stretch, repeat, round, space), `border-radius` (incl. elliptical `/` radii and percentages; rounds backgrounds, borders, shadows and images), [`corner-shape`](#corner-shapes) (squircle, bevel, scoop, notch, square and `superellipse()` corners), `box-shadow` (outer and `inset` shadows; a blur is drawn as fading bands, truly transparent over whatever is behind it), `overflow` (`hidden`, `clip`, `auto` and `scroll` clip to the padding box, following its rounded corners, also in table cells; `overflow-x`/`overflow-y`; `overflow-clip-margin` moves the edge of `overflow: clip` to the content, padding or border box, grown or pulled in by a length), `outline` and `outline-offset` (all border styles, `outline-style: auto` as Chrome's focus ring; follows rounded corners, and a wrapped inline gets one outline round all its lines, as in Chrome), `width`, `height`, `min-`/`max-width`, `min-`/`max-height` (percentages as in browsers; see [Percentage heights](#percentage-heights)), the logical `inline-size`, `block-size` and their `min-`/`max-` forms, `min-content`, `max-content` and `fit-content` widths (also `-webkit-` spelled) that size a box from its content, also as a flex or grid item, `stretch` and `-webkit-fill-available`, which fill the containing block less the box's margins (also for heights and the minimums and maximums), `box-sizing`, `aspect-ratio` (incl. `auto <ratio>`; also in shrink-to-fit widths, with `min-`/`max-height`, and on tables), `object-fit` and `object-position` on images (SVG files too), `object-view-box` (`inset()`, `rect()` and `xywh()`), which crops and zooms an image to a part of it, `clip-path` (`inset()`, `rect()`, `xywh()`, `circle()`, `ellipse()`, `polygon()`, `path()`, reference boxes, and `url(#id)` of a `clipPath` in inline SVG), and the legacy `clip: rect()` on absolutely and fixed positioned boxes |
| Text | `color`, `font`, `font-family`, `font-size`, `font-weight`, `font-style`, `font-stretch` (also by its new name `font-width`), `font-variation-settings`, `font-optical-sizing` (see [Variable fonts](/docs/fonts/#variable-fonts)), `font-kerning`, `font-synthesis` and its longhands, `font-size-adjust`, `font-variant-position` and `font-variant-east-asian` (see [Font properties](/docs/fonts/#font-properties)), `line-height`, `text-align` (incl. justify, `start` and `end`), `text-justify` (see [Text wrapping and justification](#text-wrapping-and-justification)), `direction`, `unicode-bidi`, `text-decoration`, `text-transform`, `text-indent` (lengths, percentages, `hanging` and `each-line`), [`text-emphasis`](#emphasis-marks) and its longhands, [`text-box`](#trimming-text-boxes), `text-box-trim` and `text-box-edge`, `letter-spacing`, `word-spacing`, `white-space`, `overflow-wrap`/`word-wrap`, `word-break` (`break-all`, `keep-all`), `line-break` (`auto`, `strict`, `normal`, `loose`, `anywhere`; see [CJK line breaking](/docs/languages/#chinese-japanese-and-korean-line-breaking)), `vertical-align` (keywords, lengths and percentages such as `-0.125em` for icons; `top` and `bottom` align to the line box and `text-top`, `text-bottom` and `middle` to the parent's font, images and inline-blocks too, also for smaller inline text such as a currency sign at the top of a price, and nested `sup` and `sub` are raised again from their parent, as in Chrome), `text-shadow` (several shadows, a true Gaussian blur, and underlines and line-throughs get the shadow too), `text-overflow` (`ellipsis`, `clip` or a string such as `" [more]"`, on a box that clips its overflow), `text-decoration-style` (`solid`, `double`, `dotted`, `dashed`, `wavy`, the last four drawn with Chrome's thickness, dash lengths and wave shape), `text-decoration-color`, `text-decoration-thickness`, `text-underline-offset`, `text-underline-position` (`under` below the descenders and `from-font`, as in Chrome), `text-decoration-skip-ink` (`auto`, the default, leaves gaps where descenders cross an underline, as in Chrome; `none` and `all`), `-webkit-text-stroke` (outlined text that stays selectable) with `paint-order`, `text-align-last`, `tab-size`, `font-variant: small-caps` (the font's own small capitals, or synthesized from capitals when it has none), `font-variant-numeric` and `font-feature-settings` (see [OpenType features](/docs/fonts/#opentype-features)), `line-clamp` and `-webkit-line-clamp` (with an ellipsis, or the mark `block-ellipsis` sets, such as `"… read more"`, or `line-clamp: 3 "… more"`), `hyphens: manual | none | auto` (see [Hyphenation](/docs/languages/#hyphenation)), `hyphenate-character`, `hyphenate-limit-chars`, `text-wrap` (`balance`, `pretty`), `writing-mode` (see [Vertical text](#vertical-text)), `text-spacing-trim` (see [CJK punctuation trimming](/docs/languages/#cjk-punctuation-trimming)), `initial-letter` (see [Drop caps](#drop-caps)). Lines break as in Chrome: at spaces, after hyphens and dashes, at `&shy;` (showing a hyphen) and `&#8203;`, and between Chinese, Japanese and Korean characters following the kinsoku rules; a word too wide for its line overflows unless `overflow-wrap` or `word-break` allows breaking it. Text whose `font-family` is just `monospace` gets browsers' smaller default size of 13px instead of 16px. `line-height: normal` comes from the font's own metrics, rounded to whole pixels as Chrome does, and border widths snap to whole pixels. Text is kerned as in Chrome: from the font's GPOS or `kern` table, and for the standard fonts from the Liberation fonts browsers use in their place. Embedded fonts get their standard ligatures (GSUB `liga`/`clig`, such as fi and ffi) as in Chrome, except in letter-spaced text; `font-variant-ligatures: none` or `font-feature-settings: "liga" 0` turns them off |
| Backgrounds | `background-color`, `background-image` and `background` with `url()` images (PNG, JPEG, GIF, WebP, BMP, TIFF, and SVG files drawn as vectors; an SVG file without a `viewBox` stretches to `background-size`, as in Chrome) and `image-set()` (Chrome's print choice: the first option of 1x or more by resolution, drawn at its pixel size over that resolution), `linear-gradient()`, `radial-gradient()`, `conic-gradient()` (pie charts and colour wheels, drawn as smooth PDF shadings) and their `repeating-` forms (several layers allowed; colour interpolation methods such as `in oklch`, `in oklab` and `in hsl longer hue`, as Tailwind 4 writes them, also work); `background-repeat` (incl. `space`, `round`), `background-position` (incl. edge offsets like `right 10px bottom 5px`), `background-size` (`cover`, `contain`, lengths), `background-origin`, `background-clip` (incl. `text`, also as `-webkit-background-clip`), `background-blend-mode`, and `background-attachment: fixed`, which places an image against the paper, the same on every page, and shows it where the box is, as Chrome prints it (gradients move with their box). Inline elements such as `<span>`, `<mark>` and `<code>` get the same backgrounds, borders and outer and inset shadows as blocks, including images, gradients, `border-radius` and clipping to text; `box-decoration-break: slice | clone` (also `-webkit-box-decoration-break`) decides whether a background and border split over several lines is laid out as one box or repeated on each line, as in Chrome. Repeated images are written once as PDF tiling patterns. `url()` in a linked stylesheet is relative to the stylesheet and follows the same file access rules as `<img>`. As in Chrome's print output, the background of `<html>`, or else of `<body>`, fills every page area (images and gradients too, positioned against the root box and continuing from page to page); `@page { background: <colour> }` also colours the page margins. `opacity` on SVG |
| Flexbox | `flex-direction`, `flex-wrap`, `flex-flow`, `flex`, `flex-grow`/`-shrink`/`-basis`, `order`, `justify-content`, `align-items`, `align-self`, `align-content`, `gap`, `margin: auto`. The first and last child's margins stay inside a flex item. A wrapping column flex box of fixed height starts a new column when one is full, `min-width: 0` lets a flex item shrink below its longest word, and an item taller than its fixed-height row (a Bootstrap progress bar) stays in place, as in Chrome. Images stretch like other flex items (`align-items: normal` or `stretch`), and an item stretched to its row is laid out at that height, so an absolutely positioned child with `bottom` sits at its bottom edge. Charts.css charts draw as in Chrome |
| Grid | the `grid` shorthand (template forms and `auto-flow`), `grid-auto-flow: dense` packing, `grid-template-columns`/`-rows` (lengths, `%`, `fr`, `auto`, `min-content`, `max-content`, `minmax()`, `fit-content()` capped at its length, `repeat()` incl. `auto-fill`/`auto-fit`), `grid-auto-rows`/`-columns`, `grid-auto-flow`, `grid-template-areas`, `grid-template`, named lines (`[name]`), `grid-column`/`-row` (line numbers, names and `span`), `grid-area` (incl. area names), `subgrid` in `grid-template-columns`/`-rows` (see [Subgrid](#subgrid)), `gap`, `justify-items`/`-self`, `align-items`/`-self`, `justify-content`, `align-content`, `place-*` (an image in a grid stretches with an explicit `stretch`) |
| Columns | `column-count`, `column-width`, `columns`, `column-gap`, `column-rule` (all border styles), `column-span: all`, `column-height` and `column-wrap`, `column-fill`, `break-before`/`-after: column`, `break-inside: avoid-column` (see [Multi-column layout](#multi-column-layout)) |
| Variables | custom properties (`--name: value`) and `var(--name, fallback)`, anywhere including shorthands; a declaration whose `var()` cannot be substituted unsets its property, as in Chrome. `if()` picks a value by `media()`, `supports()` or `style()` conditions, such as `width: if(media(width < 500px): 100%; else: 50%)` |
| Math functions | `calc()`, `min()`, `max()`, `clamp()`, `round()`, `mod()`, `rem()`, `abs()`, `sign()`, `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`, `atan2()`, `pow()`, `sqrt()`, `hypot()`, `log()` and `exp()`, and `sibling-index()` and `sibling-count()` (an element's place among its siblings, for staggered colours and sizes), for lengths, numbers and angles, nested in any combination and mixing units (`calc(100% - 2em)`, `min(100%, 600px)`, `clamp(1rem, 2.5vw, 2rem)`), with `var()` inside them. Percentages resolve against the property's own reference (the containing block's width for `width` and margins, the parent's font size for `font-size`), so they work in widths, heights, margins, padding, flex bases, grid tracks, gaps, positions, translations, font sizes and borders |
| Positioning | `float` and `clear` (with text wrapping round [float shapes](#float-shapes); an empty clearfix `div` moves what follows below the floats and makes its container grow round them); `position` (`relative`, `absolute`, `fixed`; `sticky` is drawn as `relative`, as in Chrome's print output) with `top`, `right`, `bottom` and `left`, `inset`, and the logical `inset-inline` and `inset-block` with their `-start`/`-end` longhands (the inline side follows `dir` and `direction`); `z-index`. An absolutely positioned child of a flex or grid container takes no room in its rows or columns and is placed by its offsets, and a `position: relative` table cell is the containing block of its positioned content, so corner ribbons and badges on cards and cells land where Chrome puts them. An absolutely positioned box inside a `position: relative` inline element (a tooltip under a word, a badge on its corner) is placed against that inline element, and a `position: fixed` box is painted by its `z-index` among the page's content, both as in Chrome |
| Transparency | `opacity` (a block is painted as one PDF transparency group; an inline `<span>` fades its text and background), translucent colours everywhere (`rgba()`, `hsla()`, `#rrggbbaa`, `transparent`), gradients that fade to `transparent` (as a soft mask). Blurred box shadows, repeated gradient tiles with translucent stops and SVG gradients with `stop-opacity` are truly see-through, over images too. PDF/A-2 and 3 and PDF/UA allow all of this |
| Effects | `filter`: `grayscale()`, `sepia()`, `saturate()`, `hue-rotate()`, `invert()`, `opacity()`, `brightness()` and `contrast()` recolour the box's text, borders and backgrounds as vectors (images through their pixels), while `blur()` and `drop-shadow()` are applied to the rendered box at 144 dpi, and text under `blur()` stays selectable and searchable; `mix-blend-mode` (all separable and non-separable modes, as PDF blend modes) and `isolation`; [masks and `backdrop-filter`](#masks-and-backdrop-filter) |
| Transforms | `transform` (`translate()`, `translateX()`/`Y()`, `scale()`, `scaleX()`/`Y()`, `rotate()`, `skew()`, `skewX()`/`Y()`, `matrix()`), `transform-origin`, and the individual `translate`, `rotate` and `scale` properties. Gradients, background tiles and SVG patterns inside a transformed box turn and scale with it. [3D transforms](#3d-transforms) are drawn flat |
| Generated content | `::before`, `::after` and `::marker` with `content` (strings, `url()` images at their own size and gradients, as in Chrome, `attr()`, `counter()` (also `counter(list-item)`), `counters()`, `open-quote`/`close-quote` with the `quotes` property (`none`, `auto`, or string pairs; `auto` follows `lang` as in Chrome, with the CLDR quotes for German, French, Italian, Dutch, Swedish, Polish, Russian, Japanese and more), and for paged media `target-counter()`, `target-text()`, `leader()`, `string()` and `content()`), `counter-reset`, `counter-increment`, `counter-set`, `string-set` |
| SVG | `fill`, `stroke`, `stroke-width`, `fill-opacity`, `stroke-opacity`, `fill-rule`, `stroke-linecap`, `stroke-linejoin`, `stroke-miterlimit`, `stroke-dasharray`, `stroke-dashoffset`, `clip-path`, `clip-rule`, `mask`, `mask-type`, `filter`, `marker`, `marker-start`/`-mid`/`-end`, `flood-color`, `flood-opacity`, `color-interpolation-filters`, `text-anchor`, `dominant-baseline` (as CSS or presentation attributes) |
| Lists | `list-style-type` (every predefined style of CSS Counter Styles 3, such as `lower-greek`, `hebrew`, `japanese-formal`, `cjk-decimal`, `disclosure-open`, written as Chrome writes them, or a string such as `'— '`), `@counter-style` rules (every system and descriptor) and `symbols()`, also in `counter()` and `counters()`; `list-style-image` (raster images, SVG files and gradients, drawn as Chrome draws a gradient bullet; falling back to the type when the image does not load), `list-style-position` (`outside` and `inside`), `list-style`, `::marker` (content, colour, font, and its own `direction`; a larger marker font or a tall marker image makes its line taller, and `content: none` removes the marker, as in Chrome) |
| Tables | `border-collapse`, `border-spacing`, cell `vertical-align`, automatic column widths, `table-layout: fixed`, a table `height` shared out over the rows, `caption-side` (`top`, `bottom`), `empty-cells`, cell `min-width` and `max-width`, and backgrounds on `thead`, `tbody`, `tfoot`, `col` and `colgroup` (see [Tables](#tables)) |
| Paging | `page-break-before`/`after`/`inside`, `break-before`/`after`/`inside` (`always`, `page`, `avoid`), `orphans`, `widows`, `@page` size, margins, borders, padding and background (colours and images), `@page :first`/`:left`/`:right`, the sixteen page-margin boxes (`@top-center` and the like), named pages (`page`), `string-set`, footnotes (`float: footnote`, `@footnote`) (see [Paged media](/docs/paged-media/)), `bookmark-level`, `bookmark-label` and `bookmark-state` (see [Links and bookmarks](#links-and-bookmarks)) |

## Units and colours {changed 1.24.0}

Units: `px`, `pt`, `pc`, `in`, `cm`, `mm`, `q`, `em`, `rem`, `%`, the font-relative `ex` (the font's x-height), `ch`
(the advance of "0"), `cap` (cap height), `ic` (the advance of 水, or one em), `lh` (the line height) and their root
versions `rex`, `rch`, `rcap`, `ric` and `rlh`, measured from the font, standard and embedded fonts alike; `vw`, `vh`,
`vmin`, `vmax`, `vi`, `vb` and the small, large and dynamic sets (`svh`, `lvw`, `dvh`, `svmin` and the like), which
all equal `vw` and `vh` on paper (the viewport is the page's content area, minus any running header and footer, in
whole pixels as in Chrome); and the container query units `cqw`, `cqh`, `cqi`, `cqb`, `cqmin` and `cqmax`. Colours: names, `#rgb`, `#rrggbb`,
`#rrggbbaa`, `rgb()`, `rgba()`, `hsl()`, `hsla()` (comma or space syntax), `hwb()`, `lab()`, `lch()`, `oklab()`,
`oklch()`, `color()` (sRGB, Display P3 and the other predefined spaces, mapped to sRGB), `color-mix()`,
`light-dark()` (the light value), `contrast-color()` (black or white, whichever contrasts more with the colour given), `currentColor`, and relative colours (`rgb(from var(--brand) r g b / 50%)`,
`oklch(from teal calc(l + 0.1) c h)` and the like, in every colour function, with the channels usable in math
functions).

## Subgrid {new 1.11.0}

`grid-template-columns: subgrid` and `grid-template-rows: subgrid` (CSS Grid Level 2) let a grid item that is itself a
grid share its parent's tracks on that axis, so the rows of nested cards or the columns of a form line up across the
whole grid. The subgrid's items take part in sizing the parent's tracks, gaps come from the parent unless the subgrid
sets its own, and line names come from the parent and from the subgrid's own list (including `repeat()` and
`repeat(auto-fill, …)`). Subgrids nest, and a subgrid that is not a grid item is laid out as `none`, as in browsers.
Rows paginate as the parent grid's rows do.

```css
.plans { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px }
.plan { display: grid; grid-row: span 3; grid-template-rows: subgrid }   /* title, features and price line up */
```

## Multi-column layout {changed 1.26.0}

`column-count`, `column-width` and `columns` lay content out the way Chrome does. Paragraphs, lists, tables and other
boxes continue from one column into the next, every column on every page is filled, and the last row of columns is
balanced (`column-fill: balance`) or filled in turn (`column-fill: auto`). `column-span: all`, `column-gap`,
`column-rule`, `break-before`/`break-after: column`, `break-inside: avoid` and `avoid-column`, orphans and widows,
repeated table headers and right-to-left columns work as in Chrome, which also ignores `break-before: page` inside
columns. A `column-span: all` heading may sit inside a `section` or `div` of the columns: the blocks around it are split,
as in Chrome, and each part keeps its share of borders, padding and margins. Footnotes called in the columns make the
columns end above the footnote area.

`column-height` and `column-wrap` (Multi-column Level 2, as in Chrome 145 and later) set rows of columns down the
page: `column-height: 100px` makes every row 100px tall, and columns that don't fit continue in a new row below it,
`row-gap` apart. A row that doesn't fit on the rest of a page starts on the next page whole. `columns: 3 / 100px` sets
both at once.

```css
.cards { columns: 3 / 220px; row-gap: 16px }   /* three columns per row, rows 220px tall */
```

## Percentage heights {changed 1.25.0}

Percentage `height`, `min-height` and `max-height` resolve as in browsers when the containing block's height is
definite: a length, a chain of percentages up to the page (`html, body { height: 100% }`), a stretched flex or grid
item, a flex item grown in a container of definite height, a column flex item flexed from a length basis
(`flex: 1 1 0`) or with a height of its own, also when the container has only a `min-height`, a stretched flex item
whose own `min-height` sizes the row, an `aspect-ratio` height, or the padding box for absolutely
positioned boxes. Children of a table cell resolve against it when the cell has a fixed height or the table has a
height. Against an `auto` height a percentage behaves as `auto`, as in browsers.

## Container queries {new 1.9.0}

`container-type` (`inline-size` or `size`), `container-name` and the `container` shorthand make an element a query
container, and `@container` rules style its descendants by the container's size: `width`, `height`, `inline-size`,
`block-size`, `aspect-ratio` and `orientation`, with `min-`/`max-` prefixes or range syntax, combined with `and`, `or`
and `not`. A name picks a container (`@container sidebar (width < 300px)`), and `style(--compact: 1)` queries a custom
property. The `cq` units are percentages of the nearest container's size. One component can then lay itself out for a
narrow sidebar and a wide main column without knowing where it is placed.

```css
.card-slot { container: card / inline-size }
.card { display: grid; gap: 8px }
@container card (width >= 400px) { .card { grid-template-columns: 120px 1fr } }
.card h3 { font-size: clamp(14px, 5cqi, 22px) }
```

A document that uses container queries is laid out again until the container sizes settle, which takes about two to
four times as long; documents without them are laid out as before.

## Tables {changed 1.24.0}

`display: table`, `inline-table`, `table-row`, `table-cell` and the other table values work on any element, with the
anonymous table, row and cell boxes CSS adds around them, so a lone `display: table-cell`, a table `div` with only
text and an `inline-table` lay out as in Chrome; `border-spacing` starts at 0 except on `<table>`. Column widths are
shared out as Chrome does: columns under a cell that spans several are sized by their own content, a percentage width
on a spanning cell is shared by the columns it spans, and percentages that add up to more than 100% are cut down from
the last column that has one. A table is never narrower than its columns' narrowest content, so a long word or URL
widens it instead of running into the next cell, and never narrower than its caption's longest word. Percentage
columns that would squeeze the other columns below their narrowest content give way in proportion, so the table keeps
its width, and an image with a percentage width in a cell shrinks with the column instead of widening the table.
Percentage columns that add up to less than 100% of a table with a width share out the rest in proportion, and a table
of `auto` width with percentage columns is as wide as the percentages need, as in Chrome. Text with
`word-break: break-all` or `overflow-wrap: anywhere` lets its cell shrink, and a CSS table without rows keeps the
width it is given.

With `border-collapse: collapse`, each shared border is drawn once and conflicts are resolved as in CSS 2.1 and Chrome:
`hidden` wins, then the wider border, then the style (double, solid, dashed, dotted, ridge, outset, groove, inset), then
cell before row, row group and table. Borders on `tr`, `thead`, `tbody` and `tfoot` take part, and cells sit inside the
border that wins on each side. Backgrounds on `thead`, `tbody`, `tfoot`, `col` and `colgroup` are painted in the CSS 2.1
order, under the cells' own. `caption-side: bottom`, `empty-cells: hide` and cell `min-width` and `max-width` work too; a `max-width` caps its
column even below the text's narrowest width, so a `nowrap` cell with `text-overflow: ellipsis` is cut at that width. A
`position: relative` cell holds its absolutely positioned content, which moves with `vertical-align` and is clipped
with the cell, and outlines on cells of a collapsed table are drawn above the table. Row, row group and column backgrounds no
longer cover the collapsed borders above them, and a collapsed table that breaks across pages is closed on every page:
under the repeated footer, which gets the table's bottom border, or under the last row, as in Chrome.

Borders on `col` and `colgroup` take part in a collapsed table's conflicts, and `visibility: collapse` on a row, row
group, column or column group removes it from the table, as in Chrome.
`border-spacing` is rounded to whole pixels, as Chrome rounds it. When a table breaks across pages, its header and
footer repeat only while they take up no more than a quarter of the page, a table whose header and first row do not
fit on what is left of the page moves to the next one whole, and a cell that spans several rows breaks with them
instead of running past the foot of the page.

## display: contents {new 1.17.0}

`display: contents` makes no box: the element's children, `::before` and `::after` included, are laid out as children of
its parent, so they become flex items, grid cells, or rows and cells of the table around it, such as a `<ul>` whose
items join a grid or a `div` that wraps table rows. The element's own border, padding, margin, background, transforms
and position do not apply, but inherited properties such as colour and font still reach its children, and counters
still count. On replaced elements and form controls (`img`, `svg`, `input`, `select`, `progress` and the like) it hides
the element, as CSS Display asks, and on the root element it acts as `block`.

## Text wrapping and justification {changed 1.23.0}

`text-wrap: balance` evens out the lines of a heading or short paragraph (up to six lines, as in Chrome), and
`text-wrap: pretty` rewraps a paragraph's last four lines so it does not end on a single short word. `text-wrap-mode`
and `text-wrap-style` are the longhands; `stable` lays out as `auto`. Neither applies beside floats, with
`::first-line`, `word-break: break-all` or `line-break: anywhere`, or on pages of different widths.

```css
h1, h2 { text-wrap: balance }
p { text-wrap: pretty }
```

With `text-align: justify`, `text-justify: auto` spreads the free space at spaces and, as Chrome does, between Chinese
and Japanese characters and CJK punctuation (Korean Hangul only at spaces). `inter-word` uses only spaces,
`inter-character` (or `distribute`) every character, as Firefox does, and `none` leaves lines unjustified. No-break
spaces stretch like spaces. Right-to-left and bidirectional lines are justified at spaces only.

`white-space-collapse` (`collapse`, `preserve`, `preserve-breaks`, `break-spaces`) sets how spaces and newlines
collapse on its own, as newer style sheets write it instead of `white-space`. `hyphenate-limit-lines: 2` lets at most two
lines in a row end in a hyphen; the line that would be the third breaks at a space instead. Chrome ignores it, so the
specification is the reference.

## Vertical text {changed 1.25.0}

`writing-mode: vertical-rl`, `vertical-lr`, `sideways-rl` and `sideways-lr` on blocks, inline-blocks, flex items and
table cells turn the box's text a quarter turn, as Chrome draws Latin text in those modes (in `vertical-lr` the
lines run from left to right, as in Chrome; floats and boxes with a size inside vertical text get their size and side
as Chrome gives them): column headers in narrow
table cells, labels along the side of a card, and spine text.

Chinese and Japanese characters stand upright, one em each, drawn with the font's vertical forms (`vert`), as Chrome
sets them. `text-orientation` chooses: `mixed` (the default) stands CJK upright and turns Latin text, `upright` stands
every character upright, and `sideways` turns them all. `text-combine-upright: all` sets an element's text across the
line in one em, as dates and numbers are set in Japanese, and images and SVG stay upright with their natural ratio.
See [Limitations](/docs/limitations/#text-and-fonts) for what is not done yet.

```html
<th style="writing-mode: sideways-lr">Quarter 1</th>   <!-- reads from bottom to top -->
```

## Float shapes {changed 1.26.0}

`shape-outside` makes the text beside a float wrap round a shape instead of the float's rectangle, as in Chrome:
`circle()`, `ellipse()`, `inset()` (with `round` corners), `polygon()`, `path()` and `shape()`, optionally with a reference box
(`margin-box`, the default, `border-box`, `padding-box`, `content-box`); a box keyword on its own follows the float's
`border-radius`. Images (PNG, JPEG, GIF, WebP) and gradients work too: pixels more opaque than
`shape-image-threshold` (0 to 1, default 0) count as the shape, so text follows the outline of a cut-out photo.
`shape-margin` grows the shape outwards. Lines beside a shape step down a pixel at a time until they fit, as in Chrome.

```css
.portrait { float: left; width: 160px; shape-outside: circle(50%); shape-margin: 12px; border-radius: 50% }
.logo { float: right; shape-outside: url(logo.png); shape-image-threshold: 0.3 }
```

## Drop caps {new 1.17.0}

`initial-letter` on `::first-letter` makes a drop cap, as in Chrome. `initial-letter: 3` (or `3 drop`) is three lines
tall and sits on the third line's baseline, `3 raise` stands on the first line, and `3 2` sinks two lines; sizes such
as `2.5` work too. The letter's font size is chosen so its cap height spans the lines, the lines beside it flow round
it like a float, and padding, borders, backgrounds and colours on the letter apply.

```css
article > p:first-of-type::first-letter { initial-letter: 3; color: #8b1e3f; margin-right: 6px }
```

## Masks and backdrop-filter {changed 1.26.0}

`mask-image`, `mask-size`, `mask-position`, `mask-repeat`, `mask-origin`, `mask-clip`, `mask-mode`, `mask-composite`
and the `mask` shorthand work on HTML elements, and so do the `-webkit-mask` spellings. Mask layers take the same
images as backgrounds (gradients, PNG, JPEG, WebP, GIF, SVG files and `data:` URIs) and are sized and tiled the same
way; `url(#id)` points at an SVG `<mask>` in the document. A mask is a PDF soft mask, so masked text stays text:
selectable, searchable and tagged. If no mask layer loads, the element is drawn unmasked, as in Chrome.
`mask-border` and its longhands (and Chrome's `-webkit-mask-box-image`) mask the element with a nine-slice image
round its border edge, with `stretch`, `round`, `repeat` and `space`, slices with `fill`, widths and outsets.

`backdrop-filter` (and `-webkit-backdrop-filter`) takes every filter function. What is behind the box is rendered at
144 dpi, filtered and drawn under the box, clipped to its border box and rounded corners; the box's own content stays
vector. Chrome's own print to PDF leaves out `backdrop-filter` and `mask-composite`; PdfPecker draws them as Chrome
shows them on screen.

```css
.fade { mask-image: linear-gradient(to bottom, black 60%, transparent) }
.glass { background: rgb(255 255 255 / 40%); backdrop-filter: blur(8px) saturate(1.4) }
```

## 3D transforms {new 1.17.0}

`translate3d()`, `translateZ()`, `scale3d()`, `scaleZ()`, `rotateX()`, `rotateY()`, `rotate3d()`, `matrix3d()`,
`perspective()`, the `perspective` and `perspective-origin` properties, and the `translate`, `scale` and `rotate`
properties with a z value or an axis are accepted. A PDF page has only flat (affine) transforms, so a 3D transform is
drawn flat: `rotateY(60deg)` makes a box half as wide, and with a perspective the box gets the scale and shear the
projection has at its centre, so it stays a rectangle or parallelogram where Chrome draws a trapezoid. A box turned
edge-on or away from the viewer is not drawn. `transform-style` and `backface-visibility` are accepted and, as in
Chrome's print output, both faces of a flip card are drawn.

## Trimming text boxes {new 1.22.0}

`text-box: trim-both cap alphabetic` (or `text-box-trim` and `text-box-edge`) trims a block's first line to the font's
cap height and its last line to the baseline, as Chrome does, so the text of a button, badge or tag sits optically
centred in its padding. The text keeps its place on the baseline and reaches past the trimmed box. Trimming passes into
a box's first and last child blocks unless their own border or padding comes between; inline-blocks, flex and grid
items and table cells trim their own lines. The edges are `text` (the font's ascent and descent), `cap`, `ex` and
`alphabetic`.

```css
.badge { text-box: trim-both cap alphabetic; padding: 4px 8px; }
```

## Emphasis marks {new 1.22.0}

`text-emphasis` (and `-style`, `-color`, `-position`, also with `-webkit-`) puts a mark over or under each character,
as East Asian text uses for emphasis: `dot`, `circle`, `double-circle`, `triangle`, `sesame`, filled or open, or a
string. The marks are drawn in the text's font at half its size, characters such as spaces and most punctuation get
none, and lines move apart to make room for them, all as Chrome draws them.

## Corner shapes {new 1.22.0}

`corner-shape` gives `border-radius` corners other shapes: `round` (the default), `squircle`, `bevel`, `scoop`, `notch`,
`square` and `superellipse(<number>)`, also per corner, per side and with the logical longhands. The shape applies to
backgrounds, borders of every style, box shadows, outlines, overflow clips, images and `clip-path` reference boxes, with
the inner edge Chrome 153 draws.

```css
.card { border-radius: 24px; corner-shape: squircle; }
.ticket { border-radius: 12px; corner-shape: scoop; }
```

## Scoped styles {new 1.23.0}

Rules in `@scope (.card) to (.card .content) { ... }` apply below each `.card` and above its limits, as in Chrome, so
component styles do not leak into the content nested inside. `:scope` and `&` stand for the root, a selector without
them matches below it, and between rules of equal specificity the one with the closest root wins. `@scope` without a
start inside a `<style>` element is rooted at the style element's parent.

```css
@scope (.card) to (.card-body) {
  :scope { border: 1px solid #ccc }
  h3 { margin: 0 }          /* the card's own heading, not those in its body */
}
```

## Typed attr() {new 1.23.0}

`attr()` with a type works in any property, as in Chrome 133 and later, so bar charts, colours and badges can come from
data attributes alone:

```html
<style>
  .bar { width: attr(data-share type(<percentage>), 0%); background: attr(data-color type(<color>), gray) }
</style>
<div class="bar" data-share="64%" data-color="#2a9d8f"></div>
```

`type()` takes any `@property` syntax, and `raw-string`, `number` and units such as `attr(data-gap px)` work too. A
failed substitution leaves the property unset, as in Chrome. A value from an attribute can never become a `url()`,
`image-set()` or any other function that loads a resource, so data from users cannot make the PDF fetch a file.

## Zoom {new 1.23.0}

`zoom: 0.8` draws an element and its content at 80%, as Chrome computes it: every absolute length on it and its
descendants (px, pt, mm, viewport units) is multiplied by the zoom, nested zooms multiply, percentages stay, and images
show their own size zoomed. Templates that Chrome users shrink with `zoom` come out the same size.

## Gap decorations {new 1.23.0}

`column-rule` now also draws lines between the columns of grid and flex containers, and `row-rule` between their rows,
as Chromium draws CSS Gap Decorations: table-like lines without borders on every cell.

```css
.grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px;
        column-rule: 1px solid #ccc; row-rule: 1px dashed #ccc; rule-break: intersection }
```

Each rule property takes a list, with `repeat()`, for different lines in different gaps; `rule-break` (`none`, `normal`,
`intersection`) sets where lines stop at spanning items and crossings, and `rule-inset` with `rule-overlap` moves their
ends. Rules are cut where a container breaks across pages, and a gap that falls on a page break draws nothing.

## Check boxes and radio buttons {new 1.23.0}

`accent-color` paints checked check boxes and radio buttons as Chrome does, with a dark mark when white would not stand
out from the accent. `appearance: none` takes the native look away: the control is drawn only by the page's CSS
(`:checked`, `::before` and `::after` included), for custom check boxes and toggle switches, and it is not made a
[form field](/docs/forms/), because a PDF field cannot know what the page's `:checked` style looks like.

## Scale content to fit a box {new 1.19.0}

`-pdfpecker-scale-to-fit: shrink` on a box with a `height` or `max-height` draws its content smaller until it fits
the box, for labels, name badges and certificates that have a fixed space for text of any length. The text reflows
wider into fewer lines before it gets smaller, and the box's own border and background keep their size. Content that
already fits is not changed, and table cells with a height scale their content too. A scaled box is drawn whole, so
like a box with `break-inside: avoid` it moves to the next page rather than across a page break. Scaled boxes nest at
most two levels deep.

```html
<div style="width: 80mm; height: 25mm; -pdfpecker-scale-to-fit: shrink">Dr. Maximiliane Alexandra von Rosenberg-Hohenstein</div>
```

## MathML {new 1.26.0}

`<math>` formulas are laid out as MathML Core lays them out, as in Chrome: fractions (`mfrac`, with `linethickness`)
with the bar on the math axis, sub- and superscripts (`msub`, `msup`, `msubsup`, `mmultiscripts` with pre-scripts),
roots (`msqrt`, `mroot`), limits and accents (`munder`, `mover`, `munderover`; movable limits become scripts in inline
formulas), tables (`mtable`, `mtr`, `mtd`, `columnalign`), and `mspace`, `mpadded`, `mphantom`, `mstyle`,
`semantics`, `maction` and `merror`. Operator spacing comes from MathML's operator dictionary, scripts shrink by level,
a single-letter `mi` is italic, and `mathcolor`, `mathbackground`, `mathsize` and `mathvariant` work.
`<math display="block">` is centred on its own line; inline math shares the baseline of the text round it. Fences,
radicals, arrows and braces stretch to their content. In a tagged PDF a formula is a `Formula` element, with
`alttext` as its alternative text.

```html
<p>The roots are <math><mi>x</mi><mo>=</mo><mfrac><mrow><mo>-</mo><mi>b</mi><mo>±</mo>
  <msqrt><msup><mi>b</mi><mn>2</mn></msup><mo>-</mo><mn>4</mn><mi>a</mi><mi>c</mi></msqrt></mrow>
  <mrow><mn>2</mn><mi>a</mi></mrow></mfrac></math>.</p>
```

## Anchor positioning {new 1.26.0}

CSS Anchor Positioning places a positioned box next to another element, as Chrome does, for callouts, labels and
notes beside a figure. `anchor-name` names an anchor (blocks, flex and grid items, tables and cells, images, inline
blocks, and inline elements over several lines), `position-anchor` picks it, `anchor()` places an inset against one
of its sides (also inside `calc()`, with a fallback), and `anchor-size()` takes its width or height. `position-area`
puts the box in a cell of a 3×3 grid round the anchor, `anchor-center` centres it on the anchor, and
`position-try-fallbacks` (`flip-block`, `flip-inline` or other areas) tries other places when the box overflows.

```css
.figure { anchor-name: --chart }
.note { position: absolute; position-anchor: --chart; position-area: right span-bottom; margin-left: 8px;
        position-try-fallbacks: flip-inline }
```

## Custom functions {new 1.26.0}

`@function` rules (CSS Functions and Mixins, in Chrome since 139) define functions with parameters, defaults and local
variables, called like `var()`:

```css
@function --space(--n: 1) { result: calc(var(--n) * 4px); }
@function --tint(--c, --pct: 30%) { result: color-mix(in srgb, var(--c) var(--pct), white); }
.card { padding: --space(2) --space(6); background: --tint(var(--brand)); }
```

`progress(value, start, end)` gives where a value lies between two others, from 0 to 1; `calc-size()` calculates
with `auto`, `min-content`, `max-content` or `fit-content` (`width: calc-size(fit-content, size + 2em)`); and a
length divided by a length is a number (`calc(1in / 1px)` is 96). Infinite lengths, such as Tailwind 4's
`calc(infinity * 1px)` radius, clamp to Chrome's largest length instead of dropping the declaration.

## Form controls {new 1.26.0}

Form controls print as Chrome prints them. Date, time, datetime-local, month and week inputs show the value in
Chrome's en-US format (`11/14/2026`, `01:45 PM`, `Week 46, 2026`) in a monospace font with a calendar or clock icon,
or the format's pattern (`mm/dd/yyyy`) when empty. A range input is Chrome's blue track and round thumb at its value,
and a colour input a grey well with a swatch. A `select` or `button` with `display: block` keeps the width of its
content. `field-sizing: content` sizes text fields, textareas and drop-downs by their value instead of their `size`,
`cols` or `rows`. Text, date and select controls become [fillable fields](/docs/forms/); sliders and colour wells are
drawn only, since a PDF has no such field.

## Frames and video {new 1.26.0}

An `<iframe>` is a 300×150 px box (or its `width` and `height`) with Chrome's inset border, showing its `srcdoc`
document with that document's own styles, clipped to the frame. A frame's `src` is never fetched, since conversion
never goes online, and web fonts inside a `srcdoc` are not loaded. A `<video>` shows its `poster`, fitted with
`object-fit: contain`, or a black box without one; its fallback content is not shown.

## Pagination {changed 1.25.0}

Lines and images are never cut in half at a page boundary; table header rows repeat at the top and `<tfoot>` rows at
the bottom of every page a table spans, as in Chrome; backgrounds and borders continue across pages. A table row that
does not fit at the bottom of a page breaks inside, cell by cell, as Chrome breaks it, with the header and footer
repeated around it; it moves to the next page whole only when a cell would have nothing before the break (its first
lines with `orphans`, an image or a drawing) or when it has `break-inside: avoid`. Rows with cells that span rows
break the same way, and a spanning cell goes on below the header repeated on the next page; a spanning cell taller than
its rows shares the extra height out over them, as in Chrome.
`break-before` and `break-after` work on table rows and row groups, `break-inside: avoid` on a `tbody` keeps a group
together, and `break-after: avoid` on a group's header row keeps it with the next row, as in Chrome.
A flex row that crosses the end of a page breaks inside its items, as in Chrome, and moves to the next page whole only
when one of its items would move whole anyway (an image, or a box with `break-inside: avoid`); `break-before` or
`break-after: page` on a flex item starts a new page between flex lines. A forced break before a box's first child
breaks before the box itself, as CSS Fragmentation says and Chrome does, so a section whose first heading has
`break-before: page` starts on the new page with its border and background, and a table of contents points at it. A grid row breaks across the page boundary where it starts, as in Chrome, and moves whole only when one of its items cannot break (a line of text, an image, or a box with `break-inside: avoid`). A table inside a flex or grid item
breaks across pages like any other table, with its header repeated, and the line or row grows to match. A paragraph that splits leaves at least `orphans` lines (default 2) at the bottom
of a page and carries at least `widows` lines (default 2) to the next. Headings keep with the content that follows
them (`break-after: avoid` in the default styles), and `break-before`/`break-after: avoid` does the same for any block.
`break-inside: avoid` keeps a block or a whole table on one page when it fits; a kept box that is taller than a page
starts on the next page and breaks there, as in Chrome. As in Chrome, a margin that runs past the end of a page is dropped or cut at the break rather than carried to the next one (except after a forced break), so a tall bottom margin makes no blank page, and a box's top and bottom borders and padding stay on the same page as its first and last content. A box shadow paints on the pages
its box reaches but never adds a page of its own.

`box-decoration-break: clone` closes each page's part of a block box that splits across pages, as Chrome prints it:
every part gets the box's top and bottom border and padding, its own corners, shadow and background, so a framed
section or card looks whole on each page. `continue: discard` keeps a box to the page it starts on (or to its `height`
or `max-height`) and leaves out the content that does not fit. `-pdfpecker-repeat: each-page`, PdfPecker's own
property, draws a box again at the top of each later page its parent continues on, such as a term's label beside a
definition several pages long.

## Links and bookmarks {changed 1.21.0}

`<a href>` becomes a clickable link, whether inline or a block (a card wrapped in a link),
and stays clickable on both pages when a page break splits it. External URLs open in the viewer's browser and `#id`
links jump to the element. Headings `h1`-`h6` become the PDF's bookmarks, nested by level; set
`PdfOptions.Bookmarks = false` to leave them out. The CSS properties from Generated Content for Paged Media control
them: `bookmark-level` makes any block a bookmark at that level, or leaves a heading out with `none`;
`bookmark-label` sets its text from strings, `attr()`, counters and `content()`; and `bookmark-state: closed` shows it
collapsed.

```css
.chapter-title { bookmark-level: 1; bookmark-label: "Chapter " counter(chapter) ": " content() }
.appendix h2 { bookmark-state: closed }
.no-bookmark { bookmark-level: none }
```

## SVG {changed 1.26.0}

Inline `<svg>` and SVG files (in `<img>` and as `url()` backgrounds, including `data:image/svg+xml` URIs) with `path` (all commands, arcs included), `rect` (incl. rounded), `circle`, `ellipse`, `line`,
`polyline`, `polygon`, `text` and `tspan` (`x`, `y`, `dx`, `dy` and `rotate`, as lists that place each character, `text-anchor`, `dominant-baseline`, `direction`,
registered fonts and right-to-left text), `textPath` (text along a path, with `startOffset` and the path's `pathLength`, as in Chrome),
`g`, `use` (also of a `symbol`, gradient or clip path defined in another inline SVG on the page, with the symbol's `viewBox` fitted into the `use` size), nested `svg`, `image` (raster images and SVG files, with `preserveAspectRatio`; inside an SVG file only
`data:` URIs load, as in browsers), `viewBox`, `preserveAspectRatio` and `transform`, drawn as vector paths. Percentages in coordinates and sizes resolve against the viewport, as in Bootstrap's
`width="100%"` placeholder images. Icons drawn with `<use href="#id">` from a sprite of symbols that is itself hidden
(`<svg class="d-none">`, as Bootstrap's icon sprites are) show as in Chrome. Strokes can be dashed with `stroke-dasharray` and `stroke-dashoffset`, scaled by `pathLength`. `opacity` on a `g`, `use` or nested `svg` fades the group as one, so overlapping children do not show through each other, and `text-decoration` on `text` and `tspan` draws underlines, overlines and line-throughs in the text's fill. `fill="context-fill"` and `stroke="context-stroke"` paint with the `use` element that draws the shape, or the shape a marker sits on, as in Chrome. A `foreignObject` lays out its HTML content, as wide and tall as the element, through the SVG's transforms and `viewBox`. `linearGradient` and
`radialGradient` (both units, `gradientTransform`, `spreadMethod`, `href` inheritance, and `stop-opacity` that is truly transparent) become PDF shadings, and
`pattern` fills and strokes (both units, `viewBox`, `patternTransform`, `href` inheritance) become PDF tiling patterns.
`clipPath` clips the elements that reference it, and `mask` (luminance or alpha, both units) becomes a PDF soft mask.
`marker` draws arrowheads and dots at the vertices of paths, lines, polylines and polygons (`orient` incl. `auto` and
`auto-start-reverse`, `markerUnits`, `viewBox`, `refX`/`refY`, clipped to the marker unless `overflow="visible"`).
`filter` is applied in pixels, at 144 dpi, and drawn as an image, with every filter primitive: `feGaussianBlur`,
`feOffset`, `feDropShadow`, `feFlood`, `feMerge`, `feComposite` (all operators), `feBlend` (separable modes),
`feColorMatrix`, `feComponentTransfer`, `feMorphology`, `feTurbulence`, `feImage`, `feTile`, `feConvolveMatrix`,
`feDisplacementMap`, and `feDiffuseLighting` and `feSpecularLighting` with distant, point and spot lights and
`lighting-color`, in linearRGB or sRGB. Primitive subregions (`x`, `y`, `width`, `height`) work as in Chrome. Text
under a filter stays selectable and searchable: an invisible copy of it is kept on top of the image. As in browsers, an SVG file is styled only by its own `<style>`
elements and attributes, not by the page's CSS, and loads nothing else.

Shapes drawn by a `use` inherit its `fill`, `stroke` and other paint, as in Chrome, so sprite icons take the colour of
their `use` and MathJax formulas follow the text colour. The geometry properties `cx`, `cy`, `r`, `rx`, `ry`, `x`, `y`,
`width`, `height` and `d: path(...)`, and `stop-color` and `stop-opacity` on gradient stops, come from style sheets
too, winning over the attributes as in Chrome. `vector-effect: non-scaling-stroke` keeps a stroke at the width the
page gives it however the drawing is scaled, so hairline gridlines survive a chart scaled to fit. CSS `transform`
works on SVG elements, turning about `transform-origin` within `transform-box` (`view-box`, `fill-box`,
`stroke-box`). The `viewBox` scale is written exactly, so formulas from MathJax, drawn at about 1,000 units per em, keep
their last glyph.

## Images {changed 1.23.0}

JPEG (embedded as-is, RGB, grayscale and CMYK), PNG (all colour types and bit depths, transparency,
interlacing), GIF (transparency, interlacing), WebP (lossy, lossless and with alpha), BMP (1 to 32 bits, palettes, RLE, bit fields
and alpha) and TIFF (uncompressed, LZW, Deflate, PackBits, CCITT G3 and G4, JPEG; strips or tiles, planar, alpha,
16-bit; bilevel images stay 1 bit per pixel), from files, `data:` URIs or
your `ResourceResolver`. Animated GIF and WebP files show their first frame, as a PDF page is still. SVG files are drawn as vectors (see [SVG](#svg)
above). Opaque PNGs are passed through without re-encoding. A JPEG photo stored on its side is turned upright by its EXIF
orientation, as browsers do (`image-orientation: from-image`, the default; `none` draws it as stored). Images are
placed on whole CSS pixels, like their borders, so a bordered image meets its border evenly on every side.

An `<img>` with `srcset` and `sizes`, and a `<picture>` with `<source>` elements, show the picture Chrome chooses when
it prints: the first source whose `media` and `type` match (with screen media, as Chrome chooses as the page loads, and
skipping types PdfPecker cannot decode, such as AVIF), and from the set the candidate nearest to 1x, with `w`
descriptors resolved through `sizes` against the page area. A 2x picture is drawn at half its pixel size. An `<embed>`
or `<object>` that points at a picture shows it as an `<img>` would, and an `<object>`'s fallback content is left
out; one that is no picture or does not load stays empty or shows its fallback. An image wider than its box overflows it, as in Chrome; an image wider than
the page makes the whole page [shrink to fit](/docs/paged-media/#shrink-to-fit), as Chrome prints it, and is scaled down
on its own only past 1.5 times the page width or with `ShrinkToFit` off. A percentage `width`, `max-width` or padding on an image is a share of
the containing block, inline images draw their border, padding, background and shadow, and vertical margins on inline
images and SVG take room in the line, all as in Chrome.

`image-rendering: pixelated` or `crisp-edges` keeps an enlarged small image, such as a QR code or pixel art, sharp in
every viewer: its pixels are written as blocks, where some viewers would smooth them. `-pdfpecker-image-quality: 80`
writes images as JPEGs at that quality, and `-pdfpecker-image-max-resolution: 150dpi` downsamples images drawn denser
than that, judged by the size each is drawn at; both are inherited, so a document sets them once on its root. A
smaller version replaces an image only when it is smaller, and transparency stays lossless.

An `<img>` whose picture is missing (no `src`, a file or `ResourceResolver` that finds nothing, or data that cannot be
decoded) prints its `alt` text instead, as Chrome does, in the text style around it plus the image's own border,
padding, colour and font; this works for Markdown's `![alt](missing.png)` too. Without alt text, or with `alt=""`, a
missing image keeps an empty box of the width and height given.
