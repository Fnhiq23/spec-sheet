# spec-sheet

**Fill four fields, get a one-page spec sheet you can print to PDF — in the browser, or in CI.** Nothing is uploaded, no account, no build step, no dependencies.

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

## Two ways to run it

### 1. In the browser

```
open index.html      # that is the whole install
```

### 2. In CI (the useful one)

The point of the CLI is not generating HTML — it is **failing the build when the sheet is not fit to send**. No standard family named, no digit in the tolerance, no packing numbers, no open items: the job goes red instead of the sheet going out.

```bash
python3 cli/specsheet.py check examples/spec.json      # exit 0
python3 cli/specsheet.py check examples/bad.yaml       # exit 1, with reasons
python3 cli/specsheet.py build examples/spec.json -o dist/spec-sheet.html
```

```yaml
- uses: Fnhiq23/spec-sheet@main
  with:
    spec: specs/uniport-630a.json
    out: dist/spec-sheet.html
    strict: "true"          # fail the job when a field is missing
    max-chars: "1200"      # or when it stops fitting on one page
```

Outputs: `html` (path) and `problems` (the reason list, usable in a PR comment).

A spec file is JSON, or the small YAML subset people actually write by hand:

```json
{
  "product":   "Distribution board, wall-mounted, 630 A",
  "standard":  "IEC 61439-1 / -2, form 3b, IP54, IK08",
  "tolerance": "Busbar alignment ±0.5 mm, welds Ra 3.2, powder coat 80 µm",
  "packing":   "1 set / plywood crate, 6 crates / 20' GP",
  "open_items": ["Cable entry: top or bottom — buyer confirms at order."],
  "issued_by": "Delivery Studio · desk@wgteam.cn"
}
```

## What it is not

- Not a catalog generator, not a CMS, not an ERP export.
- No upload: the browser version never sends the form anywhere; the CLI never calls the network.
- No PDF library: it emits print-ready HTML with an `@page A4` rule, so the output is a real vector PDF from the browser, not a screenshot.

## Who made it

Delivery Studio — one-page product sheets, quotations and proposals for B2B buyers. Field notes: https://github.com/Fnhiq23/export-document-field-notes

MIT.
