# CSSM 502 — Assignment 05: LLMs as Annotators

**Author:** Mehmet Ali TARIM (0095611)  
**Course:** CSSM 502 — Advanced Data Analysis (Dr. M. Fuat Kına, Koç University)

## Deliverables
- `A5_notebook.ipynb` — Full reproducible workflow (TweetEval fetch, prompt definitions, leakage check, Ollama API calls with JSON schema & disk caching, evaluation metrics, plots, and Excel/PDF export).
- `A5_annotations.xlsx` — Three-sheet workbook (`annotations`, `metrics` with best combination highlighted, `prompts`).
- `A5_report.pdf` — One-page summary report with full 3×3 F1 table, heatmap, qualitative error analysis, and limitations.
- `cache/` — Cached JSONL responses for all 900 local LLM calls (`3 models × 3 strategies × 100 tweets`).
- `A5_gold_100.csv` — Fixed 100-tweet balanced evaluation split (`50` positive / `50` negative) sampled from `cardiffnlp/tweet_eval` (`hate`, `test`, `random_state=42`).

## Models Evaluated (Local Ollama, `temperature=0.0`, `seed=42`)
| Model | Provider | Exact Tag | Digest |
| :--- | :--- | :--- | :--- |
| Qwen2.5-7B | Alibaba | `qwen2.5:7b` | `845dbda0ea48` |
| Llama3.1-8B | Meta | `llama3.1:8b` | `46e0c10c039e` |
| Mistral-7B | Mistral AI | `mistral:7b` | `6577803aa9a0` |

**Top Performer:** `Qwen2.5·FS` (`F1 = 0.8148`, `Precision = 0.7586`, `Recall = 0.8800`, `Accuracy = 0.80`).

## Reproducibility
```bash
# Requires local Ollama with the 3 pinned tags pulled (no API keys required)
ollama pull qwen2.5:7b && ollama pull llama3.1:8b && ollama pull mistral:7b
# Re-running A5_notebook.ipynb reads cached JSONL outputs instantly without re-querying.
```
