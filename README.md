# BEV_Camera_LiftSplatShoot

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images, targets from LiDAR and 3D boxes |
| Verdict | **pass** - converged, above the constant map |
| Metric | val IoU, vehicle area (0.8 m cells) = **0.4173** (reference: chance / trivial baseline = 0.0435) |
| Training loss, first 10 % → last 10 % | 0.9335 → 0.11266 |
| Compute | 0.022 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Lift, Splat, Shoot (Philion & Fidler 2020): depth distribution per image cell lifts the features to 3D, sum pooling into the bird's-eye view. Workshop: one camera, depth from the bird's-eye-view loss only; with the image of another frame 0.0162; 10000 steps, batch 8; peak VRAM 1.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/cambev4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/cambev4.py --model lss
python - <<'EOF'
import json; print(json.load(open("runs/cam4_lss/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
