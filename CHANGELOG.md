# Changelog

## Unreleased

- Corrected two unsupported permissive license labels in `models.json` and the README catalog: `imdb-sentiment` is no longer labelled `CC0 Public Domain`, and `language-detection` is no longer labelled `CC BY-SA 4.0`. Both are now `unverified`. Existing `Research use only` and `Academic use` labels are unchanged. Every model now has a `commercial_use` field (`yes`, `no`, or `unverified`).
- The MIT License in `LICENSE` covers this repository's own files only (README, `AGENTS.md`, `CHANGELOG.md`, and the `models.json` catalog structure). It does not cover training data or model weights, which keep the per-model `license` and `commercial_use` values in the README table and in `models.json`.
