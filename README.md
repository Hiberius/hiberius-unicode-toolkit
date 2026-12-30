<!-- markdownlint-disable-file MD041 -->

<p><a href="https://hiberius.github.io/hiberius-unicode-toolkit/"><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 767px)" srcset=".github/cover-still-phone.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/cover-still.webp"><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Remove invisible characters. Keyboard keys spell HELLO. In the middle there is an extra pink key, U+200B: a character that is there and nobody sees."></picture></a></p>

# Find and remove invisible characters in any text

Paste a text and see what your eyes miss: zero width spaces, direction marks, odd blanks. Clean it with one click. It is one HTML file, it works without internet, and nothing you paste leaves your browser.

**[Open it in your browser](https://hiberius.github.io/hiberius-unicode-toolkit/)** · [Download the file](#download--run) · [The characters](#special-unicode-characters-reference)

One file, no dependencies, no network requests, MIT.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: Paste any text into the page. The invisible characters light up. One click and the text is clean."></picture></p>

## Four tools in one page

| Tool | What it does |
|------|--------------|
| **01 Inject / Watermark** | Insert an invisible character at a chosen interval to fingerprint a piece of text, so you can later prove which copy leaked. Optionally hide a short secret message with zero-width steganography. |
| **02 Scan / Detect** | Paste any text to reveal every hidden or suspicious character inline, listed with its exact code point, name and category. Also extracts any hidden steganographic message. |
| **03 Clean / Sanitize** | Strip zero-width, bidirectional and control characters from untrusted input before you store, publish or commit it. Defends against *Trojan Source* attacks. |
| **04 Character Library** | A searchable reference of special and useful Unicode characters with one-click copy. |

## Who it's for

- **Security engineers & developers**: sanitize untrusted input and detect [Trojan Source](https://trojansource.codes/) bidirectional-override attacks hidden in code and commits.
- **Writers, journalists & legal teams**: invisibly watermark confidential documents so a leaked copy can be traced back to its recipient.
- **Support & moderation teams**: spot text that has been tampered with using invisible characters.
- **Anyone**: clean messy text pasted from PDFs, chat apps or design tools that carries stray non-breaking spaces and control codes.

## How it works

Everything runs in your browser, in plain JavaScript. There is no server, no build step, no dependencies and no telemetry.

- A single, curated dataset of special Unicode code points is the source of truth for all three engines (detect / clean / reference), one list, no drift.
- **Detection** classifies each code point into `zero-width`, `bidi-control`, `unusual-space` or `control`, then rebuilds the text safely in the DOM using `textContent` only (never `innerHTML`), so pasted text can never execute.
- **Sanitization** filters the string by category with toggles for whitespace normalization, collapsing and Unicode `NFC` normalization.
- **Steganography** encodes a secret into UTF-8 → binary → zero-width bits (`U+200B` = 0, `U+200C` = 1), delimited by Word Joiners (`U+2060`), and reverses the process to extract it.
- Emoji are read whole, through `Array.from` and code points. Combined emoji (a family, for example) and some Arabic and Persian words contain a real zero width joiner: for those, untick "Remove zero-width & invisible formatting" before you clean.

The page makes **zero network requests**, verify it yourself in your browser's Network tab.

## Download & run

Pick whichever is easiest:

**1. Use it online (nothing to install)**
Open the live demo: <https://hiberius.github.io/hiberius-unicode-toolkit/>

**2. Download the single file**
Download [`index.html`](https://raw.githubusercontent.com/Hiberius/hiberius-unicode-toolkit/main/index.html) → double-click it → it opens in your browser and works offline forever. You can rename it to anything (e.g. `hiberius.html`).

**3. Clone the repo**

```bash
git clone https://github.com/Hiberius/hiberius-unicode-toolkit.git
cd hiberius-unicode-toolkit
open index.html      # macOS
# or: xdg-open index.html   (Linux) start index.html   (Windows)
```

No Node, no npm, no dependencies. The tooling in this repo (linters, CI) is only for contributors.

## Usage guide

### 01 Inject / Watermark

1. Paste your text into **Input**.
2. Choose **Inject every N chars** and the **character type** (default: `U+200C` ZWNJ).
3. *(Optional)* Type a **secret message** to embed invisibly.
4. Click **Inject** (or press <kbd>Ctrl/Cmd</kbd>+<kbd>Enter</kbd>). Copy or download the result.

The output looks identical to the input but carries an invisible fingerprint. Give each recipient a different interval/character and you can later identify the source of a leak by scanning their copy.

### 02 Scan / Detect

1. Paste suspicious text into **Input**.
2. Click **Scan**. Every hidden character is shown as a colored chip (`U+XXXX`), listed with name and count, and any embedded secret message is extracted automatically.

A green verdict means the text is clean; an amber verdict lists exactly what was found.

### 03 Clean / Sanitize

1. Choose your **sanitization rules** (sensible defaults are pre-selected).
2. Paste text into **Input** and click **Clean**. Copy or download the sanitized output.

### 04 Character Library

Search by name, code point or category, then click **Copy** to grab any character.

## Special Unicode characters reference

Some of the characters it knows (the in-app **Library** is searchable and copyable):

| Code point | Name | Category |
|-----------|------|----------|
| `U+200B` | Zero Width Space (ZWSP) | Zero-width |
| `U+200C` | Zero Width Non-Joiner (ZWNJ) | Zero-width |
| `U+200D` | Zero Width Joiner (ZWJ) | Zero-width |
| `U+2060` | Word Joiner | Zero-width |
| `U+FEFF` | Zero Width No-Break Space (BOM) | Zero-width |
| `U+00AD` | Soft Hyphen | Zero-width |
| `U+202D` | Left-to-Right Override (LRO) | Bidi control |
| `U+202E` | Right-to-Left Override (RLO) | Bidi control |
| `U+2066`–`U+2069` | Directional Isolates (LRI/RLI/FSI/PDI) | Bidi control |
| `U+00A0` | No-Break Space (NBSP) | Unusual space |
| `U+2003` | Em Space | Unusual space |
| `U+3000` | Ideographic Space | Unusual space |
| `U+2028` / `U+2029` | Line / Paragraph Separator | Unusual space |

The full list (invisible formatters, all bidi controls, every unusual space and a set of handy symbols) lives in the app.

## Security & privacy

- **No network requests.** No fonts, scripts, images or analytics are fetched from anywhere.
- **Strict Content-Security-Policy** meta tag blocks external connections.
- **No `innerHTML` with user data**: pasted text is always inserted as text, never parsed as HTML.
- **No dependencies**: nothing to audit, nothing to get a CVE.
- Scanned by **CodeQL** on every push (see [Actions](https://github.com/Hiberius/hiberius-unicode-toolkit/actions)).

See [SECURITY.md](SECURITY.md) to report a vulnerability.

## Responsible use

HIBERIUS is a defensive and productivity tool. The watermarking and steganography features are intended for legitimate uses such as tracing document leaks, security research and education. **Do not** use it to bypass content filters, deceive people, or facilitate academic dishonesty. You are responsible for how you use it and for complying with the laws and policies that apply to you.

## The skill behind it

The same engine, packaged as an Agent Skill so an AI assistant can run it on your files
instead of you pasting text into a page:

**[invisible-text-forensics](https://github.com/Hiberius/invisible-text-forensics)**: scan, clean, extract and watermark from the command line, a full character catalogue, six
attack patterns, and a CI gate. It also knows the rule this page cannot enforce for you:
ZWJ inside an emoji sequence or an Arabic word must not be stripped.

```bash
npx skills add Hiberius/invisible-text-forensics
```

It is one of [ten](https://github.com/Hiberius/hiberius-skills) built the same way.

## Contributing

PRs welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Please keep the tool a single dependency-free HTML file.

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=hiberius-unicode-toolkit) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. We make small tools like this one for businesses: one page, one job, no training needed.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=hiberius-unicode-toolkit)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## License

[MIT](LICENSE) © Hiberius
