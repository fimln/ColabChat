# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

ColabChat is a single-notebook Google Colab chatbot for academic FAQs. All logic runs inside `colabchat.ipynb`. There is no build system, no test runner, and no local server. Changes are applied by editing notebook cells and re-running them in Colab.

## Notebook Structure

The notebook has 24 cells. Cell numbers in comments and markdown headers match the logical cell number (1-indexed), not the raw array index. Code cells by logical number:

| Cell | Contents |
|---|---|
| 1 (code, index 1) | Config constants: `MODEL_NAME`, `HIGH_CONFIDENCE`, `MEDIUM_CONFIDENCE`, `OLLAMA_TIMEOUT_SECONDS`, `GRADIO_PORT`, `LOG_PATH` |
| 2 (code, index 3) | System dependency install (Ollama, cloudflared, Gradio) |
| 3 (code, index 5) | Ollama server startup with readiness poll |
| 4 (code, index 7) | Model pull and verification |
| 5 (code, index 9) | FAQ_KB loaded from embedded JSON string via `json.loads("""...""")` |
| 6 (code, index 11) | `normalize_text()`, `SYNONYM_MAP`, `ABBREVIATION_MAP` |
| 7 (code, index 13) | `match_faq()`, `debug_match()`, `INTENT_PRIORITY` |
| 8 (code, index 15) | `call_ollama()`, `build_kb_context()` |
| 9 (code, index 17) | `mask_sensitive_text()`, `write_log()`, `route_response()` |
| 10 (code, index 19) | Gradio UI (`gr.Blocks`, `chat_fn`, examples list) |
| 11 (code, index 21) | Cloudflare Quick Tunnel startup |
| 12 (code, index 23) | Smoke tests |

## FAQ Knowledge Base

`FAQ.json` at the repo root is the source-of-truth for editing FAQ entries. To deploy changes, paste the file content into Cell 5 as the string inside `json.loads("""...""")`.

Each FAQ entry requires: `id` (unique), `category`, `question`, `aliases` (list of exact-match strings), `keywords` (list), `answer`, `contact`, `updated_at`, `source`, `source_url`.

## Matching Algorithm

```
combined_score = max(exact_score, 0.55 * fuzzy_score + 0.45 * keyword_score)
```

- Exact score: 1.0 if normalized query matches any alias or question exactly
- Fuzzy score: `difflib.SequenceMatcher` ratio
- Keyword score: fraction of FAQ keywords present in query

Thresholds (Cell 1): `HIGH_CONFIDENCE = 0.82`, `MEDIUM_CONFIDENCE = 0.65`.

To guarantee high-confidence routing for a Gradio example, the example string must match an alias exactly after `normalize_text()` is applied. Add the alias to the FAQ entry if it does not exist.

## Ollama Integration

`call_ollama()` in Cell 8 hits `POST http://127.0.0.1:11434/api/chat` with `stream: false` and `think: false`. The function signature must use `timeout=OLLAMA_TIMEOUT_SECONDS` (the Cell 1 constant), not a hardcoded value.

Ollama is only called on the high-confidence path. Medium and low-confidence paths return static strings without calling Ollama.

## Logging

Each interaction is appended to `colabchat_logs.jsonl` (path from `LOG_PATH`). Numbers with 6+ digits and email addresses are masked by `mask_sensitive_text()` before logging.

## Public Access

Two options for public URL:
- Cloudflare Quick Tunnel (Cell 11): URL changes every restart.
- `share=True` in `demo.launch()` (Cell 10): Gradio's built-in tunnel; simpler, also changes every restart.

Colab's built-in localhost mirror is session-scoped and cannot be shared externally.

## Reading the Notebook

The Read tool cannot open `colabchat.ipynb` directly (too large). Use this instead:

```bash
python -c "
import json, sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8', errors='replace')
with open('colabchat.ipynb', encoding='utf-8') as f:
    nb = json.load(f)
for i, c in enumerate(nb['cells']):
    print(f'[{i}] {c[\"cell_type\"]}')
    print(''.join(c['source'])[:500])
    print()
"
```
