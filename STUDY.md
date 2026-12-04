# ksr25-latent-subgoal-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Latent subgoals: can a colony invent the intermediate it was never given?

| | |
|---|---|
| OMEGA seal | OMEGA-000001653 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T21:24:26Z |
| Merkle root | `dbb7d181ab9fc9a74dabf654baee98f50a6e16b2b91d516e2d917d5357f881a5` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PENDING_SEALED_RUN** |
| Files | 10 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr25-latent-subgoal-rsi-2026-12-02/`.

## Contents

- `KSR25_FREEZE.json`
- `KSR25_GATES.json`
- `KSR25_REPORT.json`
- `KSR25_REPORT.md`
- `KSR25_RESULTS.json`
- `KSR25_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_ksr25_offline.py`
