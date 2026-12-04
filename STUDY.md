# e424n-working-set-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** At equal content, the retrieval index is the mechanism, not the headcount.

| | |
|---|---|
| OMEGA seal | OMEGA-000000590 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T16:24:22Z |
| Merkle root | `1ad14bc7a0756cfbb464dc4b7bf0ff6fec8d857730862a8ded15362047d9e85d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e424n-working-set-2026-11-27/`.

## Contents

- `E424N_ACCEPTANCE_REGISTRY.json`
- `E424N_DEVIATIONS.json`
- `E424N_EXTERNAL_REVIEW_STATUS.json`
- `E424N_FINAL_REPORT.md`
- `E424N_LIMITATIONS.md`
- `E424N_MANIFEST.json`
- `E424N_NEXT_PLAN.md`
- `E424N_OMEGA_SEAL.json`
- `E424N_PREREGISTRATION.json`
- `E424N_PREREGISTRATION_FREEZE.json`
- `E424N_PUBKEY.pem`
- `E424N_PUBLIC_SUMMARY.md`
- `E424N_RUN_REPORT.json`
- `E424N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e424n_offline.py`
