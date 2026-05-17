# ColabChat

Rule-based academic FAQ chatbot that runs entirely inside a single Google Colab notebook, with a Gradio UI accessible publicly through Cloudflare Tunnel.

## How It Works

1. The user's question is normalized (lowercased, abbreviations expanded, synonyms replaced) and scored against every FAQ entry using exact match, fuzzy ratio, keyword overlap, and intent/phrase bonuses
2. If the top score is >= 0.82 (high confidence), the FAQ answer is returned directly with the associated contact info. Ollama is not called.
3. If the top score is >= 0.65 but < 0.82 (medium confidence), the top 3 candidate topics are listed and the user is asked to rephrase. Ollama is not called.
4. If the top score is < 0.65 (low confidence), the question is forwarded to Ollama with a general academic fallback prompt that allows cautious answers outside the FAQ
5. Every interaction is logged to a JSONL file with long numbers and email addresses masked before writing

## Requirements

- A Google Colab runtime (CPU is sufficient)
- Internet access for pulling the Ollama model on first run

All other dependencies (Ollama, cloudflared, Gradio, requests) are installed automatically by the notebook.

## Usage

1. Open `colabchat.ipynb` in Google Colab
2. Run all cells from top to bottom
3. Wait for the Cloudflare Tunnel URL to appear in Cell 11 output
4. Open the URL in any browser

Example tunnel URL output:

```
https://xxxx-xxxx-xxxx.trycloudflare.com
```

The URL changes every time the runtime restarts.

## Configuration

All constants are defined in Cell 1 (code cell):

| Constant | Default | Description |
|---|---|---|
| `MODEL_NAME` | `qwen3.5:2b` | Ollama model used for answer rewriting |
| `HIGH_CONFIDENCE` | `0.82` | Threshold for direct answer route |
| `MEDIUM_CONFIDENCE` | `0.65` | Threshold for clarification route |
| `GRADIO_PORT` | `7860` | Local port for the Gradio UI |
| `OLLAMA_TIMEOUT_SECONDS` | `120` | Max wait time per Ollama request |
| `LOG_PATH` | `colabchat_logs.jsonl` | Path for the interaction log |

## Matching Algorithm

If the normalized query matches a question or alias exactly, the score is 1.0. Otherwise:

```
base_score    = 0.55 * fuzzy_score + 0.45 * keyword_score
combined_score = min(base_score + intent_bonus + phrase_bonus, 0.99)
```

- **Fuzzy score**: `difflib.SequenceMatcher` ratio between the query and the best-matching candidate text (question or any alias)
- **Keyword score**: fraction of the FAQ entry's keywords present in the query
- **Intent bonus**: up to +0.25, added when the query contains a topic keyword (e.g., `krs`, `cuti`, `tesis`) and the FAQ ID is in that topic's priority list
- **Phrase bonus**: up to +0.35, added when the query contains a specific multi-term phrase that maps to a particular FAQ ID (e.g., `isi krs`, `daftar yudisium`, `aktif kembali cuti`)

The top 3 candidates are returned. Only the highest-scoring one determines the response route.

## FAQ Knowledge Base

The FAQ is defined as a Python list of dicts in Cell 5. Each entry requires:

```python
{
    "id": "unique_id",
    "category": "Category Name",
    "question": "Main question text",
    "aliases": ["alternative phrasing 1", "alternative phrasing 2"],
    "keywords": ["keyword1", "keyword2"],
    "answer": "Official answer text.",
    "contact": "Contact info if applicable",
    "source": "Source URL or document name",
    "updated_at": "YYYY-MM-DD"
}
```

The notebook validates all entries on load and raises an error on missing fields or duplicate IDs.

## Logging

Each interaction is appended to `colabchat_logs.jsonl` as one JSON object per line:

```json
{
  "timestamp": "2026-05-17T10:00:00+00:00",
  "user_question_masked": "bagaimana cara isi krs",
  "matched_faq_id": "krs_001",
  "confidence": 1.0,
  "route": "high_confidence",
  "ollama_used": false,
  "latency_ms": 1240
}
```

Numbers with 6 or more digits and email addresses are masked before logging.

## Notebook Structure

| Cell | Type | Contents |
|---|---|---|
| 1 | markdown | Project overview and component analysis |
| 2 | code | Configuration constants |
| 3 | markdown | Dependency install overview |
| 4 | code | System and Python dependency install |
| 5 | markdown | FAQ knowledge base overview |
| 6 | code | FAQ_KB definition and validation |
| 7 | markdown | Text normalization overview |
| 8 | code | `normalize_text()` |
| 9 | markdown | Matcher overview |
| 10 | code | `match_faq()` and `debug_match()` |
| 11 | markdown | Ollama client overview |
| 12 | code | `call_ollama()` |
| 13 | markdown | Response router and logging overview |
| 14 | code | `route_response()` and `write_log()` |
| 15 | markdown | Gradio UI overview |
| 16 | code | Gradio UI and launch |
| 17 | markdown | Cloudflare Tunnel overview |
| 18 | code | Cloudflare Tunnel startup |
| 19 | markdown | Smoke test overview |
| 20 | code | Smoke tests |

## Limitations

- The Colab runtime is not persistent. All data including logs is lost when the runtime disconnects unless you mount Google Drive or copy files out manually.
- The Cloudflare Quick Tunnel URL changes on every runtime restart. For a stable URL, use a named Cloudflare Tunnel with a registered hostname.
- The Ollama model runs on CPU in Colab free tier, which makes general fallback responses slower. Switching to a GPU runtime reduces latency.
