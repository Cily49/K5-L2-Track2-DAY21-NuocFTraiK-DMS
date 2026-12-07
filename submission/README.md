# Day 21 DMS submission — group g03

The submission contains A/B/C before and after exports, D's independent c1-r2 overlap exports, manifests, normalized annotations, automated QC reports, reviewer decisions, the point-level overlap adjudication, completed QC form, and final QC decision.

- Final reviewer: C. D confirmed the c1-r2 overlap was annotated independently.
- Final QC result: **Release** for this checked set under the lab rule; see `qc/qc_summary.json` and `report.md`.
- The 26 c1 overlap landmark coordinate differences were adjudicated individually to A in `qc/landmark_adjudication.csv`. Raw annotator exports remain unchanged.
- `qc/before/` and `qc/after/` preserve raw automated check outputs; human dispositions are recorded in `qc/review_log.csv`.
- No media, previews, credentials, or server task IDs are included in this submission directory.

## Versions and reproduction

- Toolkit: `dms_lab 1.1.0`; guideline: `dms-lab-v1.1`.
- CVAT: group A/B/C reported `2.81.0`; D's local preparation log records `2.84.0`.

Run from the repository root with the project dependencies installed:

```powershell
python -m dms_lab normalize --input submission/exports/before --out work/recheck_before
python -m dms_lab check --input work/recheck_before --out work/recheck_qc_before
python -m dms_lab normalize --input submission/exports/after --out work/recheck_after
python -m dms_lab check --input work/recheck_after --out work/recheck_qc_after
python -m dms_lab normalize --input submission/exports/overlap --out work/recheck_overlap
python -m dms_lab compare --ref work/recheck_after --pred work/recheck_overlap --intersect --out work/recheck_agreement.json
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out work/recheck_qc_summary.json
```

## Contributions

| Member | Contribution |
|---|---|
| A | Annotated c1 state and landmarks; revised c1 after QC, including the frame 86 eye boundary. |
| B | Annotated c2 state and landmarks; reviewed phone and occlusion cases. |
| C | Annotated c3 state and landmarks; reviewed flags, adjudicated overlap points, and assembled the final report. |
| D | Independently annotated the c1-r2 state and landmark overlap. |

Detailed findings are in `report.md`.
