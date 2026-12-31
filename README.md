# spec-sheet

**Fill four fields, get a one-page spec sheet you can print to PDF.** Nothing is uploaded, no account, no build step, no dependencies — one HTML file.

▶ **Use it here: https://www.wgteam.cn/spec-sheet/**

---

## The four fields

A buyer with two quotations open does not read your catalog. He reads for four things, and if all four are on one page he can decide without a phone call:

| Field | What goes in it |
| --- | --- |
| **Standard line** | The standard, the clause, the grade — `IEC 61439-1/-2, form 3b, IP54`. Not "high quality steel". |
| **Tolerance & finish** | Numbers. `±0.2 mm on mating faces, Ra 3.2, 85 µm hot-dip`. |
| **Packing unit** | Pieces / box, box / pallet, pallet / container. This is what turns a unit price into a landed cost. |
| **Open items** | What the drawing leaves unfinished, and who decides it. Every RFQ has gaps; naming them is the difference between a supplier who read the drawing and one who priced a picture. |

If any of the four lives in a second document, the comparison stops and the deal goes back to email.

## What it is not

- Not a catalog generator, not a CMS, not an ERP export.
- No upload: everything runs in the browser, the form never leaves the page.
- No PDF library: it uses the browser's own print dialog with an `@page A4` rule, so the output is a real vector PDF, not a screenshot.

## Run it locally

```
open index.html      # that is the whole install
```

Fork it, change the labels to your own field names, keep the print CSS.

## Who made it

Delivery Studio — one-page product sheets, quotations and proposals for B2B buyers. Field notes: https://github.com/Fnhiq23/export-document-field-notes

MIT.
