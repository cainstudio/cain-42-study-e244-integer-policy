# e244-integer-policy-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000185 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T02:27:05Z |
| Merkle root | `8622c156bc5ab511e4ed7eff5c3ecfbbe1289633a7a94d591147fe6469e69ee2` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e244-integer-policy-2026-11-25/`.

## Contents

- `E244_ACCEPTANCE_REGISTRY.json`
- `E244_API_LEDGER.jsonl`
- `E244_FINAL_REPORT.md`
- `E244_LIMITATIONS.md`
- `E244_MANIFEST.json`
- `E244_MODEL_OUTPUTS_COMMITMENT.json`
- `E244_NEXT_RESEARCH_PLAN.md`
- `E244_OMEGA_SEAL.json`
- `E244_POLICY_COMMITMENTS.json`
- `E244_POLICY_REPORT.md`
- `E244_PREREGISTRATION.json`
- `E244_PREREGISTRATION_FREEZE.json`
- `E244_PUBLIC_SUMMARY.md`
- `E244_RUN_REPORT.json`
- `E244_SALT_REVEALED.json`
- `E244_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e244_offline.py`
