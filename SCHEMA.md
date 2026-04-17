# Agora Registry — index.json schema

The registry is a single JSON file mapping domains to curated LoRA adapter
entries. Clients (Kira, agora agents) fetch it at startup and on routing
misses, cache it locally, and use it to decide whether to download a remote
adapter for a given query.

Ground truth for any one adapter lives in its repo's `agora-manifest.json`.
This index carries only what a client needs to **filter, rank, and decide**
without fetching every manifest.

## Top-level shape

```json
{
  "version": 1,
  "updated": "YYYY-MM-DD",
  "domains": {
    "<domain>": [ <entry>, <entry>, ... ]
  }
}
```

- `version` — schema version. Bump on breaking changes.
- `updated` — last time the index file was modified (ISO date).
- `domains` — map of domain name → list of entries. A domain can list any
  number of adapters; clients rank and pick.

## Entry shape

```json
{
  "repo_id": "ziksy/medical-lora",
  "description": "Short human-readable summary",
  "keywords": ["amoxicillin", "dosage", ...],
  "base_models": ["Qwen/Qwen2.5-14B-Instruct"],
  "ranks": {"Qwen/Qwen2.5-14B-Instruct": 16},
  "size_mb": {"Qwen/Qwen2.5-14B-Instruct": 132},
  "eval": {"base_avg": 6.1, "lora_avg": 7.3, "improvement": 1.2, "pass": true},
  "license": "apache-2.0",
  "language": "en",
  "trust": "verified",
  "updated": "YYYY-MM-DD",
  "also_matches": ["weather", "navigation"]
}
```

### Required

- `repo_id` — HuggingFace repo containing the `agora-manifest.json` and adapter files.
- `description` — one-line summary for display.
- `keywords` — fallback routing signals. Clients may match user queries against these.
- `base_models` — list of base model IDs this entry provides adapters for.
- `eval` — object with `base_avg`, `lora_avg`, `improvement`, `pass`. Primary ranking signal.
- `trust` — one of `verified` (curator-reviewed), `community` (open submission), `experimental`.
- `updated` — ISO date of the adapter (not the index).

### Optional

- `ranks` — per-base-model LoRA rank. Helps clients estimate VRAM / quality.
- `size_mb` — per-base-model GGUF file size. Helps clients budget download bandwidth.
- `license` — SPDX identifier.
- `language` — ISO 639-1 code (`en`, `es`, ...).
- `also_matches` — additional domains this adapter is also useful for. Clients
  should NOT duplicate the entry under those domains — they look it up on demand.

## Ranking (client-side)

Suggested order within a matched domain list:
1. Filter out entries where the client's active base_model isn't listed.
2. Filter by `trust` tier if the client opted into a restricted set.
3. Sort by `eval.pass` desc, then `eval.improvement` desc, then `updated` desc.
4. Break ties by smaller `size_mb` (cheaper to pull first).

## Contributing

Open a PR against `index.json` adding your entry under the matching domain.
Include a link to your HF repo containing `agora-manifest.json`, eval scores,
and training data. Community submissions start at `trust: "community"`;
curator review upgrades to `verified`.
