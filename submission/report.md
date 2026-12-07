# Day 21 DMS report — group g03

## Scope and QC result

The A/B/C final exports cover three 480-frame clips and three landmark tasks with four anchor images each: 1,440 state frames, five event records (three confirmed and two pending), 12 faces, and 600 landmark points. The after-QC check found no errors or blockers. The four automatic review flags have reviewer C dispositions in `qc/review_log.csv`: the two clip-end eye closures remain partial/pending and are not positive events; the c2r eyebrow points remain occluded with reason `hair`; and the c3 left-eye points at frame 178 remain occluded with reason `hand`. The latter two estimates were retained because the point locations had evidence. Other c3 occlusions are documented in the exports: sunglasses at frame 233 and mask at frame 319.

The QC census is recorded in `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml`, and `qc/qc_summary.json`. Before correction, the driver ID issue was systemic and two short events were confirmed; the before decision was **Rework (batch)**. After correction, confirmed error rates were 0/1,440 state frames, 0/600 landmark points, and 0/5 events; with permission, reference, coverage, and review marked complete, the course rule returns **Release** for this checked set. This is a sample/QC decision under the lab rubric, not accuracy against gold or a real-world performance claim. The completed reviewer form is `qc/qc_form.csv`.

## Difficult cases and corrections

- **c1 event boundaries:** before QC flagged a 29-frame yawn interval and a 3-frame eyes-closed interval as below their event thresholds. Both were corrected and no longer appear as after-check errors. The eyes-closed interval at frames 466–479 touches the clip boundary; it is retained as partial/pending, not a positive event.
- **c1 eye transition:** at frame 86 both eyes and the aggregate eye state are `half`; the 71–85 closure spans only 15 frames, so no positive eyes-closed event is emitted there. Frames 188–193 show asymmetric eyes and use `eye=unknown` with reason `asymmetric`.
- **c2 phone event:** the confirmed phone event spans frames 99–128 (30 frames). The c2r LaPa image has both eye clusters outside with reason `sunglasses`.
- **c2r landmark visibility:** five `longmayphai` points on the LaPa image remain `occluded` with reason `hair`. Reviewer C accepted the estimated positions because the image provides evidence; the visibility flag is recorded as a false positive.
- **c3 hand occlusion, frame 178:** all eight `mattrai` points remain `occluded` with `visibility_reason=hand`. Reviewer C accepted the estimates because the visible hand/face boundary provides evidence; the flag is recorded as a false positive.
- **c3 event boundary:** the 16-frame eyes-closed interval at frames 125–140 meets the event threshold. The 8-frame interval at frames 472–479 touches the clip end; it is retained as partial/pending, not a positive event.
- **Other c3 occlusions:** at frame 233 both eye clusters are marked `outside` with reason `sunglasses`; at frame 319 the outer and inner mouth clusters are marked `outside` with reason `mask`.

## Independent overlap and adjudication

D confirmed completing c1-r2 independently without seeing A's labels. Before point-level adjudication, the comparison reported exact state agreement on 480/480 c1 frames, one matched eligible event (F1 1.0), and 26 coordinate points outside the 5 px landmark tolerance out of 150 (NME 0.00895), with no visibility-status disagreements. These are annotator agreement measures, not accuracy against gold.

Reviewer C visually adjudicated all 26 coordinate differences individually against the source image and selected A's coordinates for each, as recorded with both annotators' coordinates and the decision in `qc/landmark_adjudication.csv`. A was closer to the visible contour and evenly spaced landmark path on the reviewed overlays. The original A and D exports were left unchanged; the adjudication is documented separately.

## Limitations

The clips are synthetic and the LaPa stills are a separate real-image exercise. Model-assisted state suggestions were reviewed in CVAT; MediaPipe blendshape scores are not the lab's visibility thresholds. There is no gold accuracy result. The final decision applies to this group's checked annotations under `dms-lab-v1.1` only.
