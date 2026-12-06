# KSR-85 — synthesizing the missing operator

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

KSR-84 showed eight repair actions repaired **0/116** `no_consistent_decomposition` failures. KSR-85 changes the
**action space**, not the policy: compose available operators with projections and depth-1 terms, deconvolve on
the expanded basis, admit exactly, and **retain the winning terms** in an inherited term library.

## Result (12 seeds × 5 arms)

| contrast | SYNTH | control | diff | Holm | gate |
|---|---|---|---|---|---|
| S1 held-out vs no synthesis | 0.524 | 0.510 | +0.014 | 0.118 | null |
| S2 vs random constructors | 0.524 | 0.514 | +0.010 | 0.084 | null |
| S3 vs human rule (head-to-head) | 0.524 | 0.525 | −0.001 | 0.92 | null |
| S4 zero-class repair | 0.133 | 0.000 | +0.133 | 7.3e-04 | **PASS** |

- **Zero-class repair: SYNTH 13.3%, every fixed-action control 0.0%.** Random constructors and shuffled
  evidence also repair nothing, so the effect is the synthesized operator, not compute.
- **Cost per repaired failure: 0.83× the human rule** (S5 PASS).
- **Held-out capability did not move** by the SESOI bar (+0.014). The operator works at the mechanism level,
  not yet at the task level.

## Verify

```bash
python3 -I verify_ksr85_offline.py .   # 18/18
```

Integrity: Merkle `365ef1e8…`, seal OMEGA-000002018, tamper 7/7 rejected. External novelty and reproduction
remain **PENDING**.
