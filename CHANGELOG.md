# Changelog

## 0.2.0 — 2026-08-11

- **Builds on released Mojo 1.0.** The pixi channel moved from
  `max-nightly` to `max` and the dependency pin from `>=1.0.0b3.dev…` to
  `>=1.0,<2`; CI installs `mojo==1.0.0` from PyPI instead of the nightly
  index with `--prerelease allow`. The weekly drift check still runs
  against the latest nightly, so the repo still reports when the language
  moves under it. No source changes were needed.
- README test count corrected: 29 → 32. Robustness re-checked with
  1,350 mutated documents — zero crashes, zero hangs.

## 0.1.0 — 2026-07-05

Initial release. Liberal SRT and WebVTT parser with format auto-detection,
both timestamp separator conventions, speaker extraction (WebVTT voice
spans and the plain `Speaker Name:` convention), WebVTT NOTE/STYLE/REGION
and cue-settings handling, CRLF/BOM support, and glued-cue recovery.
Round-trip `to_srt`/`to_vtt` serialization, plus transcript utilities
(`plain_text`, `cues_between`, `duration_ms`). 29 tests, fuzz-tested
against 1,300+ mutated documents with zero crashes and zero hangs.
