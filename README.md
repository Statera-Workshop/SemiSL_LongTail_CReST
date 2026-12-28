# SemiSL_LongTail_CReST

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36-LT (imbalance 10), 10 % labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | balanced test top-1 (36 classes, long-tailed training) = **0.861** (reference: chance / trivial baseline = 0.6564) |
| Training loss, first 10 % → last 10 % | 0.73081 → 0.06463 |
| Compute | 0.042 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

CReST (Wei et al. 2021): FixMatch for half the steps, then the unlabelled crops pseudo-labelled by the model are added to the labelled set with class-rebalancing inclusion rates mu_k = (n_(K+1-k) / n_1)^(1/3) (rarest class highest), FixMatch continues for the second half (2 generations); Crop36-LT: 1044 labelled (max 71 / min 7 per class), 9529 unlabelled, 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b5.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b5.py --model crest
python - <<'EOF'
import json; print(json.load(open("runs/semib_crest/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
