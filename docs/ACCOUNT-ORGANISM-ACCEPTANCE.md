# Account organism acceptance · singulyar-llm

## Role in the shared mechanism

This repository supplies the local inference artifact and instruction layer consumed by the Singulyar adapter. It is an inference component, not the Semantic Core's authority for deciding whether a transformed meaning is correct.

## Existing executable checks

- CI smoke: `python3 tests/test_smoke.py`.
- Model-part integrity (when release assets are available): `python3 СБОРКА/ПРОВЕРКА_ЦЕЛОСТНОСТИ.py`.
- Full reconstruction check: `python3 СБОРКА/ПРОВЕРКА_ЦЕЛОСТНОСТИ.py --merge`.

## Evidence boundary

The smoke test checks repository structure, not inference quality, semantic preservation, or model correctness. A successful smoke run must not be reported as proof of the Semantic Core. Model-part SHA-256 checks establish byte integrity against the repository manifest; they do not establish semantic truth.

## Cross-organism acceptance still required

A real written-text fixture must pass through the adapter and Semantic Core, with source bytes, transformed text, proposition-level comparison, alternatives/UNKNOWN, evaluator output, and human decision retained as evidence.
