# Headers, footers, and page numbers

Register `DocumentHeader` and `DocumentFooter` for content repeated on each page.
Use `DocumentFinisher` for content that needs the final page count, such as
“Page 2 of 3.”

## A complete example

Save as `NumberedPdf.java`. This creates three pages with a shared header, a footer
label on the left, and page numbers on the right.

```java
import inspired.pdf.unbox.Align;
import inspired.pdf.unbox.Bounds;
import inspired.pdf.unbox.Document;
import inspired.pdf.unbox.DocumentContext;
import inspired.pdf.unbox.DocumentFinisher;
import inspired.pdf.unbox.DocumentFooter;
import inspired.pdf.unbox.DocumentHeader;
import inspired.pdf.unbox.Margin;
import inspired.pdf.unbox.Orientation;
import inspired.pdf.unbox.Padding;
import inspired.pdf.unbox.VAlign;
import inspired.pdf.unbox.internal.TextWriter;
import org.apache.pdfbox.pdmodel.PDPageContentStream;

import java.nio.file.Path;

import static inspired.pdf.unbox.Unbox.paragraph;
import static inspired.pdf.unbox.internal.SimpleFont.helvetica;
import static inspired.pdf.unbox.internal.SimpleFont.helvetica_bold;

/** Adds repeated page content and the final page count to a report. */
public class NumberedPdf {
    public static void main(String[] args) {
        try (Document document = new Document(
                Orientation.PORTRAIT, Margin.of(40), Padding.of(36, 0, 28, 0))) {
            document.add(new DocumentHeader(
                    paragraph("Example report", helvetica_bold(12))
                            .withInnerHeight(36)
                            .with(Padding.none())
                            .align(Align.LEFT, VAlign.MIDDLE)));
            document.add(new DocumentFooter(
                    paragraph("Prepared with Unbox PDF", helvetica(8))
                            .withInnerHeight(28)
                            .with(Padding.none())
                            .align(Align.LEFT, VAlign.MIDDLE)));
            document.add(new DocumentFinisher() {
                @Override
                public void finish(DocumentContext context, PDPageContentStream stream,
                                   int pageNumber, int pageCount) {
                    Bounds footer = context.getFooterBounds();
                    Bounds numberArea = footer.left(footer.right() - 120).width(120);
                    new TextWriter(helvetica(8)).write(stream, numberArea,
                            "Page " + pageNumber + " of " + pageCount,
                            Align.RIGHT, VAlign.MIDDLE);
                }
            });

            for (int page = 1; page <= 3; page++) {
                if (page > 1) {
                    document.addPage();
                }
                document.render(paragraph("Section " + page, helvetica_bold(16)));
            }
            document.finishTo(Path.of("numbered.pdf"));
        }
    }
}
```

## Why this works

Document padding reserves 36 points at the top and 28 at the bottom. The header
and footer paragraphs explicitly use those heights, so vertical centering happens
inside their reserved regions. Body content is placed between them.

Headers and footers render when a page is created. Register them before rendering
or querying page-dependent properties: even `getSpaceLeftOnPage()` can create the
first page.

The finisher runs after body rendering, when the final page count is known. Its
callback receives a one-based page number, total page count, and a content stream
for that page. Write to the **supplied stream**. The library closes that stream
after the callback; do not close it yourself or call `document.render(...)` from
the finisher.

`TextWriter` is the existing low-level text helper in
`inspired.pdf.unbox.internal`. It writes directly into bounds without moving the
document cursor. The example reserves a separate right-hand area for the numbers;
keep the left footer label short enough to leave that area clear.

## Things to keep in mind

- Header and footer content must fit the padding you reserved. Adding listeners
  does not automatically increase that space.
- Call a finishing method once so the page numbers are appended once.
- This example uses the same page geometry throughout. For mixed page sizes or
  orientations, the finisher callback does not expose the individual `PDPage`;
  keep a uniform page setup for this recipe.

See [Page layout and units](Page-layout-and-units) for the page regions and
[Tables](Tables) for table headers, which are separate from document headers.
