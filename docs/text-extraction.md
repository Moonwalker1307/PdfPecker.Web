# Text extraction {changed 1.24.0}

`PdfText` extracts the text of any PDF, not only those PdfPecker made, in reading order: as one string, or page by page
with every line and word and where it is on the page. It reads what the PDF draws, using PdfPecker's own PDF parser and
font engines, so it needs no other package either.

```csharp
// All the text, pages separated by a form feed (\f) as pdftotext does.
string text = PdfText.Extract(pdfBytes);
string report = PdfText.ExtractFile("report.pdf");

// Some pages of an encrypted PDF.
string summary = PdfText.Extract(pdfBytes, new PdfTextOptions { Password = "pw", Pages = PdfPageRange.Parse("1-3") });

// Lines and words with their positions, such as for finding a total on an invoice.
foreach (PdfTextPage page in PdfText.ExtractPages(pdfBytes))
    foreach (PdfTextLine line in page.Lines)
        if (line.Text.StartsWith("Total"))
            Console.WriteLine($"Page {page.PageNumber}, {line.Y:F0} pt from the top: {line.Words[^1].Text}");

PdfTextPage first = PdfText.ExtractPage(pdfBytes, 1);
```

`Extract`, `ExtractPages` and `ExtractPage` also take a `Stream`, and `ExtractPagesFromFile` reads the pages of a file.

## Pages, lines and words

`PdfTextPage.Text` is the page's text, with lines separated by a line feed and paragraphs by an empty line. Its
`Lines` go from top to bottom, and each `PdfTextLine` has its `Text`, its `Words` in reading order and a bounding box
(`X`, `Y`, `Width`, `Height`). Each `PdfTextWord` has its `Text`, its box, its `FontSize` and its `FontName` (such as
`Helvetica-Bold`). Positions are in points from the top-left corner of the page as it is displayed, after its rotation,
with y growing downward, like the [signature box](/docs/signatures/) and the [stamp offsets](/docs/stamping/). Boxes span
the font's usual ascent and descent, so they are close to, not exactly, the inked area. Text that runs up or down the
page gets its own lines, with their `Angle`.

## What is read

The characters come from the fonts' ToUnicode maps, encodings and glyph names, for the standard fonts and for embedded
TrueType, CFF, Type 1 and Type 3 fonts, and `/ActualText` in marked content stands for the glyphs it covers. Where a
PDF draws no space between words but leaves a gap, the gap becomes a space; kerning and letter spacing do not. Ligatures
such as `ﬁ` come out as their letters unless `ExpandLigatures` is false. Right-to-left text such as Arabic and Hebrew
comes out in logical order, and `PdfTextLine.RightToLeft` says when most of a line is. Invisible text, such as the
recognised text layer of a scanned page, is included, and text hidden by optional content (a layer that is off) is not.
The values shown in form fields and the text of stamps are included unless `IncludeAnnotations` is false.

Pages are read in parallel (`MaxDegreeOfParallelism`, default one per processor), `MaxPages` (default 100,000) limits
the work, and inputs are handled as untrusted, as with [merging](/docs/merging/). A damaged file or page throws
`InvalidDataException`, a wrong password `PdfPasswordException`.

Text drawn only as outlines or images has no characters to extract; a scanned page needs OCR first. See
[Limitations](/docs/limitations/#reading-and-changing-existing-pdfs).

## Reading order {changed 1.26.0}

A tagged PDF (PDF/UA, or any PDF with a structure tree) is read in the order of its tags. Other pages are read from
their layout: columns, boxes and text set side by side come one after the other instead of across the page line by
line, also when the columns are of unequal length, when a column starts higher than the first, and when a paragraph
runs on from the foot of one column to the top of the next. Right-to-left columns are read from the right, pages
turned with `/Rotate` as their text runs, Chinese and Japanese vertical writing down its columns, and the lines of a
skewed scan's text layer in order. Newspaper and journal columns are read one after the other too, also when their
lines sit on one baseline grid, when the gutter is narrow, and when a running head or page number sits beside them.
Table rows still make one line each, and a letter's date and signature stay in
their place.

```csharp
// The order of 1.23.0 and earlier: every line from top to bottom, across columns.
var options = new PdfTextOptions { Order = PdfTextOrder.TopToBottom };
string text = PdfText.Extract(pdfBytes, options);
```

`PdfTextOrder.Reading` is the default. The same layout analysis gives [PDF to Markdown](/docs/pdf-to-markdown/) and the
structured [PDF to HTML](/docs/pdf-to-html/) their order, so the three read a page alike. Numbers in Hebrew and Arabic
lines keep their separators and signs (1,234.56 rather than 56.234,1), and Thai, Indic and Arabic text in PDFs from
PdfPecker extracts as the letters written.

## Arabic and Hebrew presentation forms {new 1.26.0}

Fonts made for systems without shaping map every contextual glyph to its Unicode presentation form (U+FB1D to U+FDFF
and U+FE70 to U+FEFC), so their text would come out as `ﺛﻘﺎﻓﺔ` rather than `ثقافة` and a search for the plain letters
would not find it. Text extraction, PDF to Markdown and structured PDF to HTML give the plain letters, with lam-alef
ligatures as lam and alef. `PdfTextOptions.FoldPresentationForms = false` keeps the characters as the PDF has them.

## Images {new 1.20.0}

`PdfImages` extracts the images the pages of any PDF draw: photos, logos, scans and the pictures inside forms and
annotations, each once, in the order they are first drawn, with every page and place it is drawn.

```csharp
foreach (PdfExtractedImage image in PdfImages.Extract(pdfBytes))
{
    image.Save($"image-{image.Placements[0].PageNumber}{image.FileExtension}");
    Console.WriteLine($"{image.Width}x{image.Height}, drawn {image.Placements.Count} times, camera: {image.Exif?.Model}");
}
```

A JPEG that a viewer shows as it is comes out as its original bytes, with no loss and with its EXIF data
(`KeepJpeg = false` decodes it instead); every other image (Flate, JPEG 2000, CCITT, JBIG2 and the rest) is decoded with
its mask as alpha and written as PNG. Each image has its `Exif` summary (camera, dates, orientation, GPS and the whole
EXIF block) and the XMP metadata the PDF attaches to it. Placements are in points from the top-left corner, like the
text's. Images in hidden layers, soft masks, tiling patterns and Type 3 glyphs are not returned. `Pages`, `Password`,
`IncludeAnnotations`, `MaxImages` and `MaxPages` work as for text.

## Document properties {new 1.20.0}

`PdfDocumentProperties.Read` reads what a PDF says about itself, from its document information or, where that is
missing or older, its XMP metadata (so PDF/A-4 and PDF 2.0 files without document information read too):

```csharp
var p = PdfDocumentProperties.ReadFile("received.pdf");
Console.WriteLine($"{p.Title} by {p.Author}, created {p.CreationDate}, PDF {p.Version}, {p.PageCount} pages");
Console.WriteLine($"PDF/A: {p.PdfAConformance}, tagged: {p.IsTagged}, linearized: {p.IsLinearized}, encrypted: {p.IsEncrypted}");
```

It gives the title, author, subject, keywords, creator, producer, dates, custom properties and language, the PDF
version, every page's displayed size and rotation, encryption and permissions, the PDF/A and PDF/UA conformance the
metadata claims (a claim, not a check), whether the file is tagged or linearized, and the XMP packet. It also takes a
`Stream` and a password.
