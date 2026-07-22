# CANON field architecture

- Canonical physical shards: `/Users/joeltroutii/ARBITER_VERTICAL_FIELDS/canon/shards`
- Local field API: `http://127.0.0.1:8818`
- Public field API: `https://canon-api.actualgeneralintelligence.com`
- Embedding primary: `http://127.0.0.1:8000/v1/embed`
- Embedding fallback: `https://api.arbiter.traut.ai/public/embed`
- SUMMON consumes these same physical shards through compatibility symlinks under `/Users/joeltroutii/ARBITER_UNIVERSAL_FIELD/shards`.
- Vectors, metadata indexes, source dumps, and logs remain local and are excluded from Git.
