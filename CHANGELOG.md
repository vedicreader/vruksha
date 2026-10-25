# Release notes

<!-- do not remove -->

## 0.1.2
Needs litesearch>=0.1.61. litesearch 0.1.61 loads adhara, a native SQLite extension, into each connection. It also sets `ORT_DISABLE_TELEMETRY=1`, which stops an onnxruntime thread that could abort a process at exit.

## 0.1.1
`_lex_ok` merges a one-word name across romanisations through litesearch's `roman_fold`: Yudhiṣṭhira, Yudhishthira and yudhistra; Bhīṣma, Bheeshma, Bhishma and भीष्म. Two diacritic or two Devanagari spellings that differ stay apart (Rāma, Rāmā), and a near miss needs 7+ letters, the same consonants and end letters (Arjuna and Aruna stay apart). Needs litesearch>=0.1.36.

## 0.1.0
Reshaped from PMI co-occurrence to an LLM typed graph. `build_graph` primes, extracts (`extract_typed`), writes (`graph_write`, `embed_entities`) and merges duplicates (`resolve_entities`).
`cites` and `norm_cite` seed citations. `graph_search` is patched onto litesearch's `Database`. Needs litesearch>=0.1.33.

## 0.0.2
vruksha release
