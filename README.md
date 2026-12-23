# DFReL: Data-Flow-Aware Semi-Supervised Reentrancy Detection

Research code for the DFReL study on low-label smart-contract reentrancy detection. The implementation extends a controlled Jupiter-style correlation-learning baseline with identifier-level data-flow graph encoding and multi-branch pseudo-label reliability scoring.

> This repository is a reconstructed research implementation, not official Jupiter source code. The DFG is a scoped local def-use approximation; it is not a path-sensitive or interprocedural proof of exploitability.

## Repository layout

- `src/RE_DFG_v16_Paper.py`: main method and experiment CLI.
- `src/RE_DFG_v16_LossStop_Final.py`: loss-based stopping variant.
- `src/RE_DFG_v16_Compare_Final.py`: controlled comparison suite.
- `docs/RUN_GUIDE_zh.md`: detailed Chinese run guide, matrices and expected artifact layout.
- `docs/BASELINE_PROVENANCE.md`: commits and links for external baseline code used during controlled comparison.

## What is not included

Raw benchmark contracts, sealed ground-truth labels, pretrained model weights, native tree-sitter grammar binaries and large experimental outputs are not redistributed. Obtain them under their original licenses and place them under paths configured by the program.

Default input layout expected under the project root:

```text
Jupiter_Data/reentrancy/data.json
codet5-base/
parsers/libtree_sitter_solidity.so      # Linux (or tree_sitter_solidity.dll on Windows)
```

Use `--data` and `--model` arguments or set `DFREL_PROJECT` when using another layout. The legacy name `Jupiter_Data` is retained only for compatibility with the original experiment scripts.

## Environment

Install a CUDA-compatible PyTorch build for the local GPU first, then:

```bash
python -m pip install -r requirements.txt
```

Python 3.10+ is recommended. The detailed guide records the exact package versions used for the experimental environment.

## Quick checks

```bash
python src/RE_DFG_v16_Paper.py --help
python src/RE_DFG_v16_Paper.py profiles
python src/RE_DFG_v16_Paper.py self-test
```

`self-test` runs the bundled synthetic regression suite and does not require the private benchmark corpus.

## Running the v16 experiment

See `docs/RUN_GUIDE_zh.md` for the full protocol. A minimal Linux example is:

```bash
export DFREL_PROJECT="$PWD"
APP="$PWD/src/RE_DFG_v16_Paper.py"
DATA="$PWD/Jupiter_Data/reentrancy/data.json"
MODEL="$PWD/codet5-base"

PLAN="$PWD/Results/RE_v16_dev_plan"
SEALED="/private/RE_v16_dev_labels"
REPORT="/private/RE_v16_dev_results"

python "$APP" plan   --data "$DATA" --model "$MODEL" --dataset-name RE   --protocol legacy-dev --matrix v16 --budget fast   --seed 42 --split-seed 666 --fold-ids 0,1,2   --out "$PLAN" --sealed "$SEALED"

python "$APP" run --plan "$PLAN" --resume
python "$APP" score --plan "$PLAN" --sealed "$SEALED" --out "$REPORT"
```

Sealed labels are read only by the separate scoring step and are never exposed to training, threshold selection or stopping decisions.

## Reproducibility notes

- Keep the initial real-label set, split seed, model revision and software environment fixed for paired comparisons.
- Report mean and dispersion over the same repeated label subsets, and retain per-run failures rather than dropping unstable runs silently.
- Do not interpret the reliability score as a calibrated probability of label correctness.
- For the local DFG, report node budget, relation types, truncation and parser failures; do not claim path feasibility.
- If the paper is released later, add its citation and the final artifact DOI here.
