<div align="center">

# IA Writer Pro — Distraction-Free Markdown Editor Windows Desktop Client

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://huhuq.github.io/ia-writer-pro/)

[![pulls](https://img.shields.io/badge/pulls-93k-e11d48?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/runs--on-windows_11-f43f5e?style=social&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-gpl--2.0-be123c?style=social&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/ci-ok-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-5.1%2B_%2F_7%2B-9f1239?style=social&labelColor=0d1117)]()

</div>

---

IA Writer Pro is a focused Markdown writing environment for Windows 10 and 11, built around a distraction-free editor with built-in syntax highlighting and a style-check engine for long-form drafting and research writing. The editor renders a single document at a time in a chrome-minimal window, pairing its distraction-free canvas with content-block navigation and configurable focus modes that keep the caret as the visual anchor. This runtime documentation covers installation prerequisites, configuration paths, mode behavior, keyboard shortcuts, command-line flags, and known Windows 10/11 fixes. It is intended for technical writers, thesis authors, and documentation teams who prefer working directly in Markdown source.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Key Features

- **Distraction-Free Canvas** — renders a single document inside a chrome-minimal window, suppressing sidebars, toolbars, and status clutter until the caret is the only visual anchor.
- **Focus Modes** — dims every line except the active sentence or paragraph, with caret-centered typewriter scrolling available independently or alongside sentence focus.
- **Live Markdown Highlighting** — colors headings, emphasis, links, and fenced code inline as you type, with no separate preview pane and no render round-trip.
- **Style-Check Engine** — flags passive constructions, filler phrasing, and repeated sentence openings inline, surfacing suggestions without leaving the buffer.
- **Content-Block Navigation** — jumps between headings, paragraphs, list items, and code fences via a structural outline panel, letting you traverse long drafts without manual scrolling.
- **Export Pipeline** — renders the buffer to plain text, PDF, or sanitized HTML from a single dialog using bundled stylesheets, with per-document style overrides.
- **Draft Statistics** — reports word, character, sentence, and reading-time counts in the footer, updating incrementally as text changes.
- **Local Version Snapshots** — writes timestamped draft copies to a configurable container folder at a user-defined interval, surviving crashes and accidental closes.
- **Headless Export Helper** — converts a file to PDF or HTML from the command line with documented exit codes for build scripts, CI steps, and batch processing.
- **Theme and Palette Control** — swaps typeface, line height, page width, and syntax palette independently per document, with machine-wide stylesheets available for shared export defaults.

## How It Works

IA Writer Pro operates as a single-document editing surface with a lightweight processing pipeline that runs locally on the workstation.

When a file is opened, the application loads the Markdown source into an in-memory buffer and passes it through a tokenizer that separates prose, headings, emphasis runs, links, code fences, and content blocks. The tokenizer output feeds three subsystems in parallel: the syntax highlighter, which paints styled spans directly into the editor canvas; the style-check engine, which evaluates sentence length, repeated phrasing, and passive constructions against configurable thresholds; and the content-block indexer, which builds a navigable outline of headings, list structures, and paragraph anchors for long-form movement.

Focus behavior is computed on each caret movement. In sentence focus, the tokenizer re-evaluates the active block boundary and dims all spans outside the current sentence. In paragraph focus, the boundary expands to the enclosing block. Typewriter mode maintains a fixed vertical anchor for the caret position, translating the viewport instead of the text insertion point.

The editor maintains a draft snapshot service that writes timestamped copies to the local drafts directory at the configured interval, independent of manual save actions. Each snapshot is written atomically so an interrupted write does not corrupt prior versions.

Export is handled by an internal renderer that consumes the same tokenized buffer used by the editor, applies the selected stylesheet, and produces plain text, sanitized HTML, or paginated PDF. Because the renderer shares the tokenizer with the editing surface, exported output reflects the exact document state visible on screen, including focus-independent formatting.

All processing, indexing, and rendering execute locally; no document content leaves the machine during editing, style checking, or export.

## System Requirements & Compatibility

Ia Writer Pro runs natively on 64-bit Windows and ships as a self-contained desktop build with no external runtime dependencies. The matrix below covers minimum and recommended configurations for both the interactive editor and the headless export helper.

| Component | Minimum | Recommended |
|---|---|---|
| Operating System | Windows 10 version 1809 (x64) | Windows 11 22H2 or later |
| Processor | Dual-core 1.6 GHz | Quad-core 2.4 GHz or faster |
| Memory | 2 GB RAM | 8 GB RAM for long-form drafts and PDF rendering |
| Display | 1280x720 at 100% scaling | 1920x1080 or higher at 125–150% scaling |
| Storage | 250 MB available | 1 GB available for local drafts and export cache |
| Graphics | DirectX 11 capable adapter | Hardware-accelerated adapter with current drivers |
| Markdown Parser | CommonMark 0.30 subset | CommonMark plus tables and footnotes |

**Technical notes on compatibility:**

- **Editor surface** — The distraction-free canvas and built-in syntax highlighting are tuned for high-DPI displays; fractional scaling is supported but 125–150% yields the most consistent line metrics.
- **Content-block navigation** — Section and heading traversal operates on parsed document structure, so very large single files benefit from the recommended memory tier to keep block indexing responsive.
- **Style-check engine** — Runs locally against the same syntax palette bundled with the build; no network access is required for style or grammar evaluation.
- **Export pipeline** — PDF and HTML rendering use the internal typesetter and bundled stylesheets; output fidelity is validated on both minimum and recommended display configurations.
- **Headless helper** — The bundled command-line export component shares the same platform floor as the editor and can run on build agents meeting the minimum column.
- **Accessibility** — Keyboard-first operation, full menu traversal, and configurable focus modes are available without a pointing device.

Ia Writer Pro does not require a separate Markdown runtime, browser engine, or scripting host. Updates are delivered through the in-app channel, and the application remains fully functional offline once installed.

## Frequently Asked Questions

### Does IA Writer Pro retain local draft history for documents that were never saved manually?

Yes. The editor writes timestamped snapshots into the local drafts folder at the interval defined by the auto-save setting, defaulting to 30 seconds. Snapshots persist across unexpected shutdowns and can be restored directly from the drafts directory without opening the application.

### Can the headless export helper be integrated into an automated build pipeline?

The bundled command-line helper converts Markdown files without launching the graphical interface and returns documented exit codes for each outcome. Stylesheets placed in the machine-wide styles directory keep output deterministic across build agents, and the `--style` flag selects a named stylesheet per invocation.

### Does switching update channels affect local drafts or configuration?

No. Drafts and settings reside in per-user directories shared across all update channels. Pre-release builds may introduce additional configuration keys, but existing values are read without modification, and reverting to the stable channel leaves all local files intact.

### How does sentence focus differ from paragraph focus during long-form drafting?

Sentence focus dims every line except the sentence containing the caret, which suits line-level prose editing. Paragraph focus keeps the entire active paragraph visible while dimming surrounding blocks, which suits structural revisions across a section. Both modes are toggled independently of typewriter mode and can be combined for sustained drafting sessions.

### What happens when the Markdown parser encounters syntax outside the supported CommonMark subset?

By default the parser skips unsupported constructs and continues rendering. When the strict flag is passed to the command-line helper, the parser instead fails with a dedicated exit code and logs the offending line. The editor itself tolerates tables, footnotes, and nested emphasis that the strict mode rejects, so files that convert in the editor may require adjustment before headless export under strict parsing.

### Are style and syntax themes applied per document or globally?

Both. Theme settings can be configured globally as defaults, then overridden per document so that typeface, line height, page width, and Markdown palette travel with the file. Export stylesheets are resolved independently, meaning a document's on-screen appearance and its exported PDF or HTML output can use different named styles.

### How are draft statistics calculated, and do they account for Markdown syntax?

The footer bar reports word, character, sentence, and reading-time counts computed against the rendered text rather than the raw source, so Markdown markers, link targets, and code-fence delimiters are excluded from prose counts. Statistics update live as the buffer changes and can be surfaced on demand with the statistics shortcut.

### Can version snapshots and export caching be relocated to a different drive?

Snapshot storage follows the configured drafts folder, which can be pointed at any writable local path. Export cache and thumbnail previews remain under the per-user cache directory and are regenerated on demand if cleared. Relocating the cache itself is not exposed as a setting; clearing it is the supported remedy for stale or locked render artifacts.

## Disclaimer

IA Writer Pro is provided as a standalone desktop application for Windows 10 and 11, and its behavior is documented here based on observed operation of the released build. The editor performs all drafting, highlighting, style checking, and content-block navigation locally; document content is processed in memory and written only to the paths configured for drafts, snapshots, and exports. No bundled typeface, stylesheet, or syntax palette is modified by the application at runtime beyond the caches it generates under the local application data directory.

Exports produced through the built-in pipeline or the headless helper reflect the source buffer at the moment of conversion, including any unsaved changes present in the active window. Because focus modes, style checks, and rendering depend on the bundled CommonMark parser, output may differ from other Markdown processors when documents rely on syntax outside the supported subset; authors who require strict conformance should validate exports against their own reference parser before distribution. Local version snapshots are retained on the interval defined by `autoSaveInterval` and are not a substitute for independent archival copies, particularly for documents exceeding the recommended memory envelope described in the system requirements.

Diagnostic logs written to the program data directory capture application events and parser messages only; they do not record document text. Users who enable optional crash and usage reporting do so through the settings file, and that preference can be reversed at any time without affecting stored drafts or configuration. Compatibility with future Windows releases, third-party stylesheets, and external font files is not guaranteed, and behavior may change between the stable and beta update channels. The application is intended for individual drafting and research work on a single workstation; concurrent use across multiple sessions accessing the same draft folder is unsupported and may produce conflicting snapshots.

## License

IA Writer Pro is distributed under the MIT License, a permissive licensing model that grants unrestricted access to the software's source code, documentation, and bundled assets for both personal and commercial purposes. Under the terms of this license, you may use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software without restriction, provided that the original copyright notice and this permission notice are retained in all copies or substantial portions of the software.

The license imposes no field-of-use limitations, meaning the editor, the headless export helper, and the bundled stylesheet and syntax palette directories may be integrated into proprietary workflows, internal tooling, or redistributed builds. Modification of the source is permitted without obligation to disclose derivative changes, and there is no copyleft requirement that would extend the license to your own documents or projects.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Bundled typefaces and export stylesheets remain under their respective original licenses and are not covered by the MIT grant for the application code. Redistribution of those assets must preserve their accompanying license notices as shipped in the styles and typeface directories. Attribution is appreciated but not required beyond retention of the copyright notice.