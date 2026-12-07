# Project Proposal Conclusions

## Agreed project direction

- **Project track:** Machine learning.
- **Planned system flow:** identify the road/lane region first, then search within that region for cars and pedestrians.
- **Planned recognition method:** HOG features with linear SVM classifiers for cars and pedestrians.
- **Proposal scope:** describe the problem, relevant algorithms, and project context using the official proposal form. Keep the distinction clear between the intended system and what has already been implemented.

## Dataset status

- **UIUC car dataset:** available locally with 550 car crops and 500 no-car crops. The existing car-only HOG/SVM experiment used 840 training crops and classified 209 of 210 held-out crops correctly. This is crop classification, not full-scene object detection.
- **Daimler pedestrian dataset:** an archive is present in the project assets and the notes identify it as a planned source. The pedestrian classifier has not been trained.
- **Lane images and full-scene evaluation images:** no dataset has been selected yet. The project still needs representative road scenes with lane annotations and/or car and pedestrian bounding boxes for development and evaluation.

## Items to confirm with the supervisor

The official ML-track requirements specify building and training a deep-learning model. The current HOG + SVM plan does not meet that requirement as written, so confirm whether the method must change or whether an approved exception applies.

The procedure also describes deployment across at least two logically connected machines, or a complex single-machine architecture with more than one output. A lane-first sequence on one machine is not automatically the required deployment pipeline; confirm the architecture expected for approval.

## Current implementation boundary

Only the car crop classifier is implemented. Lane detection, pedestrian classification, full-frame localization, bounding boxes, and the complete lane-first system remain planned work.

## Proposal preparation

The official form asks for the algorithmic problem and relevant algorithms, and says not to present the solution in that section. Do not describe planned work as already implemented or approved.