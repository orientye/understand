# CLAUDE.md

- Codex and Cursor read `AGENTS.md` at the repo root. Claude reads `.claude/CLAUDE.md`. Keep those two files the same. This repo does not commit a `.cursor/` directory; local `.cursor/` is gitignored.
- Project skills: Codex and Cursor use `.agents/skills/`; Claude uses `.claude/skills/`. Keep those copies in sync.
- Plain text docs only — no build system, no tests, no package manager.
- Prefer Unicode math characters over formal math expressions where possible, to avoid dual-format complexity:
  - Transpose: `ᵀ` (e.g. `Aᵀ`)
  - Square root: `√`, cube root: `∛`, fourth root: `∜`
  - Subscripts: `₀₁₂₃₄₅₆₇₈₉ₙ` (e.g. `x₁`, `aₙ`)
  - Superscripts: `⁰¹²³⁴⁵⁶⁷⁸⁹` (e.g. `x²`, `aⁿ`)
  - Other common symbols: `∑`, `∏`, `∫`, `∂`, `∆`, `∞`, `≠`, `≤`, `≥`, `×`, `÷`, `±`, `→`, `∈`, `⊂`, `∪`, `∩`, `∀`, `∃`
  - Only fall back to `ifndef`/`ifdef` dual-format math expressions when the notation is too complex for Unicode.
- Math formulas must support dual formats:
  - **Non-GitHub** (`ifndef::env-github[]` ... `endif::[]`): use AsciiDoc native syntax.
  - **GitHub** (`ifdef::env-github[]` ... `endif::[]`): use GitHub-flavored Markdown syntax.

  | Scope | Non-GitHub (`ifndef::env-github`) | GitHub (`ifdef::env-github`) |
  |-------|-----------------------------------|------------------------------|
  | Inline | `\(...\)`, `stem:[...]`, or `latexmath:[...]` | `$...$` |
  | Block  | `\[...\]`, `[stem]++++...++++`, or `[latexmath]++++...++++` | `` ```math ... ``` `` or `$$...$$` |

  > **Note:** Prefer `[stem]++++...++++` over `[latexmath]++++...++++`. On GitHub, prefer `` ```math ... ``` `` over `$$...$$`: fenced math is not rewritten by the Markdown preprocessor, so it avoids known `$$` failures (multiple `_{...}` subscripts, backslash sanitizing, CJK touching the delimiter). `$$...$$` remains a legal fallback.
  >
  > **Important:** Every math expression must be placed inside an `ifndef`/`ifdef` guard pair — use AsciiDoc syntax (`\(...\)`, `\[...\]`, `stem:[...]`, `[stem]++++`) inside `ifndef::env-github[]` and Markdown syntax (`$...$`, `` ```math ``) inside `ifdef::env-github[]`. Putting the wrong syntax in the wrong guard (e.g. `$...$` inside `ifndef`, or `\(...\)` inside `ifdef`) defeats the purpose. Expressions found outside any guard are also reported.
  >
  > Do NOT use `[source, math]` under any format.
  >
  > **GitHub MathJax gotcha:**
  >
  > Inside `ifdef::env-github[]` blocks, `$...$` inline math must **not** touch Chinese characters or Chinese punctuation — GitHub's MathJax parser will fail. Add a space between `$` and any adjacent Chinese character.

- After editing math in a `.asc` file, run `python tools/check-math-expression.py <file.asc>` until it reports no errors.
- Tool-call JSON truncation (Windows/Git Bash): when a Bash/Read/Edit/Write call fails with `InputValidationError: ... could not be parsed as JSON` and `You sent (first N of M bytes)` shows N < M, the cause is transport-layer truncation of the parameter, not a syntax error. It triggers when the argument contains Chinese or exceeds ~200 bytes. Do NOT retry with different quoting, heredoc, or `python -c` -- it truncates again. Instead Write a `.py` file (use `io.open(path, encoding="utf-8")` to dodge the GBK locale pitfall) and run `python script.py` as a pure-ASCII one-liner. Rule: if a Bash argument has Chinese or is > ~200 bytes, put it in a file.
- Ephemeral agent helpers (one-off patches, snippet staging) go in `temp/`, not `tools/`. Keep `tools/` for durable utilities only.
