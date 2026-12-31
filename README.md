# spec-sheet

[![spec sheet](https://github.com/Fnhiq23/spec-sheet/actions/workflows/spec-sheet.yml/badge.svg)](https://github.com/Fnhiq23/spec-sheet/actions/workflows/spec-sheet.yml)

**Fill four fields, get a one-page spec sheet a buyer can compare — in the browser, on the command line, or in CI.** Nothing is uploaded, no account, no build step, no dependencies, one file.

▶ **Browser version: https://www.wgteam.cn/spec-sheet/** · **Pinned release: [v0.1.0](https://github.com/Fnhiq23/spec-sheet/releases/tag/v0.1.0)**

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

## Install

Nothing to install. Copy one file, or run it straight from the raw URL:

```bash
curl -sO https://raw.githubusercontent.com/Fnhiq23/spec-sheet/main/cli/specsheet.py
python3 specsheet.py check examples/spec.json
```

Python 3.8+. No packages, no network calls.

## What the check actually catches

The point of the CLI is not generating HTML — it is **failing the build when the sheet is not fit to send**. Each of these is a hard failure, with the reason printed:

| Check | Fails when |
| --- | --- |
| Standard family | No recognisable standard family named (IEC / EN / ISO / DIN / ASTM / GB / JIS / UL / ANSI / BS …) |
| Tolerance has numbers | The tolerance field contains no digit — "tight tolerance" is not a tolerance |
| Finish has numbers | Same rule for surface finish / coating thickness |
| Packing has quantities | No digits in the packing line — no box count, no pallet count |
| Open items | The list is empty; an RFQ with no open items usually means nobody read the drawing |
| One page | `--max-chars` exceeded, so it will spill onto page two when printed |

```bash
python3 cli/specsheet.py check examples/spec.json      # exit 0
python3 cli/specsheet.py check examples/bad.yaml       # exit 1, prints 4 reasons
python3 cli/specsheet.py build examples/spec.json -o dist/spec-sheet.html
```

## GitHub Action

```yaml
- uses: Fnhiq23/spec-sheet@v0.1.0
  with:
    spec: specs/uniport-630a.json
    out: dist/spec-sheet.html
    strict: "true"          # fail the job when a field is missing
    max-chars: "1200"       # or when it stops fitting on one page
```

Outputs: `html` (path to the generated page) and `problems` (the reason list, usable in a PR comment).

## A spec file

JSON, or the small YAML subset people actually write by hand:

```json
{
  "product":   "Distribution board, wall-mounted, 630 A",
  "standard":  "IEC 61439-1 / -2, form 3b, IP54, IK08",
  "tolerance": "Busbar alignment ±0.5 mm, welds Ra 3.2, powder coat 80 µm",
  "packing":   "1 set / plywood crate, 6 crates / 20' GP",
  "open_items": ["Cable entry: top or bottom — buyer confirms at order."],
  "issued_by": "Delivery Studio · weiguang@wgteam.cn"
}
```

## What it is not

- Not a catalog generator, not a CMS, not an ERP export.
- No upload: the browser version never sends the form anywhere; the CLI never calls the network.
- No PDF library: it emits print-ready HTML with an `@page A4` rule, so the output is a real vector PDF from the browser's own print dialog, not a screenshot.

## Related

- Unit conversions used when writing the four fields: https://www.wgteam.cn/units/
- Field notes from ~2.8k export documents: https://github.com/Fnhiq23/export-document-field-notes
- Checklist version: https://github.com/Fnhiq23/export-document-checklist

MIT.
