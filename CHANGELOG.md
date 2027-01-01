# Changelog

## 1.3.5 - 2027-01-01

- Update the XLSX reader to read-excel-file 9.3.29.
- Update the build toolchain, including Vite 8.4.6 and the minimatch 11.0.25 override.
- Refresh the pinned Pages upload action. Keep the application and its offline ZIP browser-only.

## 1.3.4 - 2026-12-16

- Update the spreadsheet reader to read-excel-file 9.3.20 and rebuild the offline application with refreshed dependencies.

## 1.3.3 - 2026-11-16

- Update PDF.js and JSZip for document previews and downloads.

## 1.3.2 - 2026-10-22

- Preserve every recipient column and output with globally unique names, including authored suffixes.
- Reject malformed CSV quoting, ragged CSV records and nonempty spreadsheet cells beyond header width without exposing values in diagnostics.
- Verify actual PDF/ZIP member counts and original worksheet row identity across queue sizes.

## 1.3.1 - 2026-10-21

- Preserve natural PDF page dimensions when scaling text into PNG output and scale minimum shrink sizes consistently.
- Retain explicit line breaks in wrapped PDF/PNG text and preflight height estimates.
- Scale mapped-field preview text with its page and display the selected local font; remove loaded local font faces when clearing or replacing them.
- Update Vite to the patched 7.3.7 line without changing the supported Node matrix or verification thresholds.
- Add output-based Chromium/Firefox rendering regressions with retained synthetic PDF, PNG and screenshot evidence.

## 1.3.0 - 2026-10-16

- Updated the Vitest/coverage test toolchain and vulnerable transitives to patched versions while retaining Node 20/24 gates and coverage thresholds.

Run preflight before generation to review row number, field ID, severity, and a plain-language
explanation. Each finding opens its original worksheet record and mapped field. Findings refresh
after field, font, output-format, and record-selection changes. Download the value-free JSON
report independently, including when errors prevent ZIP creation. Reports contain no recipient
cell values. The live document preview still displays the selected record as before.

## 1.1.0 — 2026-08-10

- Added portable project recipe export/import without template, recipient, or font data.
- Added multiline wrapping, shrink-to-fit, minimum-size, and line-height field controls.
- Added explicit local TTF/OTF loading and embedded custom fonts for PDF output.
- Added page-aware placement across multi-page PDF templates.
- Added value-free batch preflight JSON and CSV proof sheets for missing values, overflow, page,
  format, and font problems.
- Updated PDF.js to the patched 6.2.108 release after the dependency gate identified a high-severity
  advisory in the previously resolved version.

## 1.0.0 — 2026-08-03

- Released local CSV and XLSX recipient parsing.
- Added PDF, PNG, and JPEG template previews with draggable spreadsheet fields.
- Added row previews, field styling, PDF/PNG generation, collision-safe filenames, ZIP packaging, and a data-minimized manifest.
- Added responsive studio UI, explicit privacy boundaries, tests, cross-platform CI, CodeQL, Pages deployment, and release packaging.

## Version 1.2.0: reviewed improvements

Add placement guides, keyboard/numeric positioning, duplicate fields and a cancellable selected-record ZIP queue.

The preview toolbar wraps at 390 pixels. Fields support numeric percentages, arrow-key nudging (0.1%, Shift 1%), page-aware edge/center guides and duplication. XLSX worksheet selection and explicit record ranges control exports, with original worksheet row numbers retained in manifests and preflight. ZIP parts render sequentially, await an explicit download before continuing, and cap buffered document bytes at 32 MB per part with 1–50 records per part. Cancellation discards the current undownloaded part and stops subsequent work; previously downloaded parts remain. Inputs, parser memory, a single document render and compression overhead are outside that output-buffer cap. Large parts fail with guidance to select fewer records. Collision-safe names span the queue. Templates, rows and fonts stay local; a blank sample template supports an entirely local walkthrough. Automated PDF/ZIP tests verify numbering, cancellation and limits; desktop/mobile browser QA exercised numeric placement, duplication and queue cancellation. File-scheme launch, physical print accuracy and every XLSX producer are not claimed.

Validation: `npm run check`, `npm audit`, and `npm run package`.
