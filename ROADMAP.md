# Paperbat Roadmap

This roadmap turns community feedback, open issues, and the commercial-parity audit in [#44](https://github.com/TargetZero1/paperbat/issues/44) into an ordered engineering plan.

Every feature follows the same rules: pure Rust with `#![forbid(unsafe_code)]`, offline-first with zero telemetry, compact installer size, optional Cargo features for heavy dependencies, shared logic in `crates/pdf-core` exposed across Desktop, CLI, and MCP, and regression tests for each change.

## Shipped on `main` since `v1.1.6`

- **Granular PDF encryption permissions** ([#74](https://github.com/TargetZero1/paperbat/pull/74)): configurable print, copy, modify, annotate, fill-forms, assemble, and high-quality print restrictions.
- **Text-selection highlight and deeper palette** ([#103](https://github.com/TargetZero1/paperbat/pull/103), [#126](https://github.com/TargetZero1/paperbat/pull/126)): `/Highlight` markup annotations with `/QuadPoints`, Multiply blending, clean removal, and deeper Tailwind 400 swatches.
- **Word to PDF upgrades** ([#87](https://github.com/TargetZero1/paperbat/pull/87), [#120](https://github.com/TargetZero1/paperbat/pull/120)): headers, footers, `PAGE`/`NUMPAGES` fields, footnotes, tables, images, RTL layout, and an opt-in LibreOffice/Word engine.
- **CLI and MCP parity plus in-place text editing** ([#89](https://github.com/TargetZero1/paperbat/pull/89), [#114](https://github.com/TargetZero1/paperbat/pull/114), [#123](https://github.com/TargetZero1/paperbat/pull/123)): 46+ CLI commands, 44+ MCP tools with unrestricted-root startup warnings, and CLI `text-blocks`, `edit-text`, and `replace-text`.
- **Search, rendering, and OCR fixes** ([#102](https://github.com/TargetZero1/paperbat/issues/102), [#104](https://github.com/TargetZero1/paperbat/pull/104), [#111](https://github.com/TargetZero1/paperbat/pull/111), [#124](https://github.com/TargetZero1/paperbat/pull/124), [#127](https://github.com/TargetZero1/paperbat/pull/127)): crisp 1:1 physical-pixel rendering, per-document last-page memory, cross-block search highlights, macOS Homebrew Tesseract discovery, and tolerant calibre ToUnicode CMap decoding.
- **Bookmark editing and pattern-based auto-redaction core/CLI/MCP/Tauri** (Batch 1, [#44](https://github.com/TargetZero1/paperbat/issues/44)): `set_bookmarks`, `add_bookmark`, `delete_bookmark`, and offline `redact_text_patterns` (email, phone, Luhn-checked credit card, SSN, IPv4, custom terms).
- **Bookmark editor UI and offline pattern auto-redaction UI** (Batch 2, [#44](https://github.com/TargetZero1/paperbat/issues/44)): full in-drawer bookmark editing (add, rename, page target, reorder, indent/outdent, delete) wired to `cmd_set_bookmarks`, and Redact tool panel preset checkboxes, custom terms, scope/case toggles, and masked match summary report wired to `cmd_redact_patterns`, with all 21 locales at 100% parity (`1,057/1,057`).
- **Text-selection underline/strikethrough and UI polish** (Batch 3, [#44](https://github.com/TargetZero1/paperbat/issues/44) P1, [#116](https://github.com/TargetZero1/paperbat/issues/116)): `TextMarkupKind` (`Highlight`, `Underline`, `StrikeOut`) and `add_text_markup` with `/PBHl` clean removal, floating selection toolbar `U`/`S` buttons + custom HEX color picker (synced with region highlight), flexible `.doc-tab` min/max width, and 6 collapsed sticky note icon styles (`badge`, `note`, `pin`, `flag`, `star`, `dot`), with all 21 locales at 100% parity (`1,067/1,067`).
- **90-degree embedded image rotation** (Batch 4, [Discussion #119](https://github.com/TargetZero1/paperbat/discussions/119)): lossless CTM-wrapped `rotate_pdf_image` in `pdf-core` (preserves image bytes, alpha masks, and shared XObjects) wired to Tauri (`cmd_rotate_pdf_image`) and Edit Mode Rotate Left/Right 90° buttons, with all 21 locales at 100% parity (`1,070/1,070`).
- **Flatten annotations/forms and page resizing** (Phase 2 Batch 5, [#44](https://github.com/TargetZero1/paperbat/issues/44) P1): `flatten_pdf` (bakes form fields/markups into static content via `/AP /N` Form XObjects, avoids double-painting `/PBHl`/`/PBNote`, removes empty `/AcroForm`, preserves `/Link`) and `resize_pages` + `PageSizePreset` (A3/A4/A5/Letter/Legal/Tabloid or custom `WxH` pt with uniform content & annotation scaling) across `pdf-core`, CLI (`flatten`, `resize-pages`), and MCP (`pdf_flatten`, `pdf_resize_pages`).
- **Deeper sanitization and structured cross-page diff** (Phase 2 Batch 6, [#44](https://github.com/TargetZero1/paperbat/issues/44) P2): `sanitize_pdf_deep` + `SanitizeReport` (strips `/Info`, all XMP `/Metadata` streams, `/EmbeddedFiles`/`/AF`/`/Collection`, `/JavaScript`, `/OpenAction`/`/AA`, and `/PieceInfo`/`/SpiderInfo`) and `compare_pdfs_all_pages` + `DocumentDiffReport` across `pdf-core`, CLI (`sanitize --json`, `compare-all`), and MCP (`pdf_sanitize`, `pdf_compare_all`).
- **Pure-Rust table extraction and CSV/Excel export** (Phase 2 Batch 7, [#44](https://github.com/TargetZero1/paperbat/issues/44) P1): zero-dependency `extract_tables`, `export_tables_to_csv` (RFC 4180), and `export_tables_to_xlsx` (OOXML zip using existing `zip` crate, preserving leading-zero string IDs and typed numeric cells) across `pdf-core`, CLI (`tables`, `export-tables`), and MCP (`pdf_extract_tables`, `pdf_export_tables`; now **52 MCP tools**).
- **Distribution and signing**: Scoop Extras ([#19973](https://github.com/ScoopInstaller/Extras/pull/19973)) merged, AppImageHub live, SignPath Foundation approved (2026-12-30), and Azure Pipelines signing config (`azure-pipelines.yml`) plus `SECURITY.md` Code Signing Policy live on `main`.

## Phase 1 (`v1.1.8` / `v1.1.9`): Core Desktop, Privacy, and Distribution

- **TIFF / multi-page TIFF import** ([#118](https://github.com/TargetZero1/paperbat/issues/118)): evaluate `image` crate `tiff` feature binary-size impact and wire multi-page TIFF support into Images to PDF.
- **Held contributor PR reviews**: Arrange/duplicate objects ([#113](https://github.com/TargetZero1/paperbat/pull/113) for [#100](https://github.com/TargetZero1/paperbat/issues/100)) and Bengali OpenType shaping ([#112](https://github.com/TargetZero1/paperbat/pull/112) for [#101](https://github.com/TargetZero1/paperbat/issues/101)).
- **Code signing and platform builds**: SignPath-signed Windows releases once Azure DevOps is linked, official Apple Silicon + Intel macOS `.dmg` builds via Azure Pipelines ([#15](https://github.com/TargetZero1/paperbat/issues/15)), Winget merge ([#517532](https://github.com/microsoft/winget-pkgs/pull/517532)), and native Windows ARM64 ([#122](https://github.com/TargetZero1/paperbat/issues/122)).

## Phase 2 (`v1.2.0`): Commercial-Parity Workflows

- **Interactive AcroForm designer** ([#44](https://github.com/TargetZero1/paperbat/issues/44) P2): create and edit text fields, checkboxes, radio buttons, and dropdowns.
- **Opt-in virtual PDF printer handoff** ([#115](https://github.com/TargetZero1/paperbat/issues/115)): `"Paperbat PDF"` backed by the inbox Windows PDF driver and a quiet watched folder (off by default, optional post-actions).
- **Stricter default MCP filesystem roots** ([#67](https://github.com/TargetZero1/paperbat/issues/67)): move toward explicit `--read-root` / `--write-root` defaults in `v1.2.0`.
- **Android APK and mobile touch UI** ([#78](https://github.com/TargetZero1/paperbat/issues/78)): target-gated Tauri 2 Android build (`aarch64-linux-android`) and responsive mobile layout, shipping free APKs on GitHub Releases and F-Droid first before evaluating a Play Store `.aab` release.

## Phase 3 (`v1.3.0+`): Standards, Indexing, and Advanced Features

- **PDF/A validation and generation** ([#44](https://github.com/TargetZero1/paperbat/issues/44) P3) plus configurable print preflight profiles.
- **Persistent local full-text search index** ([#44](https://github.com/TargetZero1/paperbat/issues/44) P3) for large PDF collections inside PDF Spaces.
- **OCR confidence and suspect review** ([#44](https://github.com/TargetZero1/paperbat/issues/44) P1): highlight low-confidence words for quick editing.
- **Calibrated engineering measurements** ([#44](https://github.com/TargetZero1/paperbat/issues/44) P4): distance, perimeter, and area tools for drawings.
- **Optional local AI / BYOK sidebar** ([#121](https://github.com/TargetZero1/paperbat/issues/121)): evaluate strictly opt-in, off-by-default integration (starting with local Ollama) without weakening the core offline CSP.
- **Linux close crash investigation** ([#94](https://github.com/TargetZero1/paperbat/issues/94)): track WebKitGTK 2.52 SkiaGPUWorker shutdown behavior.

## How to help

Pick an open item from Phase 1 or Phase 2, open a small focused PR targeting `crates/pdf-core` first when possible, and link [#44](https://github.com/TargetZero1/paperbat/issues/44) in your PR description.
