# Lexicon Atlas data mount

An empty data directory is the expected state of a code-only checkout. The application and its builders are published here; dictionary files and generated lexical records are not.

## What the browser expects

| File or family | Role |
| --- | --- |
| `manifest.json` | Plain JSON descriptor for a compatible `lexicon-atlas-data/4` build |
| `terms.json.gz` | Indexed spellings used for search suggestions |
| `words/*.json.gz` | Shards of lexical entries and candidate senses |
| `synsets/*.json.gz` | Source definitions and semantic relationships |
| `lexical/*.json.gz` | Supplemental records such as pronunciations and forms |
| `artifact-inventory.json` | Paths, byte counts, and SHA-256 digests written by finalization |

See [Data installation](../../DATA_INSTALLATION.md) for source preparation, optional supplements, and the complete build order. You can also use a compatible finalized tree you have permission to use.

## Recognize a missing or unfinished build

```text
Lexical data is not installed
Could not load ./data/manifest.json
```

That is the status and one possible detail on an empty checkout. The term index may be reported missing first because both files are requested at startup. If the manifest exists, check that you ran `finalize_data.py` and that the gzipped terms and shard files are present. Staged JSON by itself is not ready for the browser. Run `python validate_build.py` from the repository root after finalization, then reload the interface served from `dist/`.

The validator checks the generated structure, not the truth of definitions or your rights to redistribute them. Leave generated files out of Git. Run the [corpus-free tests](../../README.md#start-locally) if you want to inspect the data path without obtaining an external dictionary.

[Back to Lexicon Atlas](../../README.md)
