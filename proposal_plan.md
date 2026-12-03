# Re-vision Proposal Planning Notes

This file summarizes the current proposal direction and the unresolved choices that Claude must not fill in by guessing. The official K14 proposal procedure and assessment rubric are in `.demo-assets/requirements/`; see `PROJECT_REQUIREMENTS_SUMMARY.md` for a navigation summary and check the original Hebrew documents for exact requirements.

## Deliverable and authority

The current requested deliverable is the **project proposal**, not the final project book. The official proposal form asks the student to define the algorithmic problem, discuss relevant algorithms and rationale, describe the project and its background, identify relevant processes/technology/data, and provide formal and timetable details. The procedure says not to present how the problem will be solved. The much longer final-book structure and formatting requirements apply later.

If this note or another project draft conflicts with the official documents, the official documents control. Confirm any uncertain interpretation with the project supervisor.

## Current project idea

- Working title: **An Intelligent Computer Vision System for Vehicle and Pedestrian Detection Using Selective Image-Region Processing**.
- Intended domain: computer vision for cars and pedestrians in selected still images.
- Intended final outcome in existing planning: identify objects and return boxes, but this scope must be checked against the approved project proposal.
- Implemented baseline: a Python/OpenCV HOG plus linear-SVM classifier for individual car/no-car crops.
- Measured result: 209/210 held-out crops classified correctly (109/110 car, 100/100 no-car); this is not a full-frame detection result.

## Do not present as completed

Pedestrian training/inference, full-frame localization, bounding boxes, a user-facing application, deployment architecture, asynchronous/parallel processing, security work, scene-level validation, and full-frame runtime measurements are not implemented in this repository.

## Decisions to resolve before finalizing the proposal

1. Which scope and project track were approved by the supervisor: machine learning, advanced algorithmic engineering, or a combination?
2. What implementation plan will address the rubric's compiled-language or integrated two-language requirement? Current code is Python-only.
3. How will the project demonstrate white-box work and meaningful implementation/adaptation of the core algorithm? Current HOG/SVM code calls OpenCV implementations.
4. If machine learning is selected, what deep-learning model and learning-process implementation will be used? Current HOG/SVM code is not deep learning.
5. How will the machine-learning deployment requirement be met: two logically connected machines in a pipeline, or a sufficiently complex single-machine architecture with multiple outputs? This has not been designed or approved.
6. What async/parallel processing, architecture layering, security, and performance/load work will be included for the selected track?
7. Does the approved scope require full object localization, or only presence classification? The current overview and proposal draft describe localization, but the approved scope is unknown.
8. What language, institution/student/supervisor fields, signed forms, timetable, actual submission date, data conditions, and formatting does the supervisor require?

Until answered, leave these as open decisions. Do not claim the current prototype satisfies the requirements.

## Data and evidence available now

- `data/uiuc/` contains 550 car crops, 500 no-car crops, and `labels.csv` with a fixed seed-42 train/test split.
- The car baseline trained on 840 crops and tested on 210 crops.
- The recorded baseline uses the OpenCV dependency pinned in `requirements.txt` (`opencv-python-headless==4.12.0.88`); results from another version are separate experiments.
- `.demo-assets/DC-ped-dataset_base.tar.gz` is a supplied archive for possible pedestrian work; the repository does not show a prepared pedestrian dataset or trained pedestrian model. Verify its source terms before use or redistribution.
- The repository contains no labeled full-frame evaluation set. Do not report box precision/recall/F1, presence performance on ordinary scenes, or frame processing speed as measured results.

## Proposal content direction

Use the official proposal form's fields and distinguish the problem, prior algorithm concepts, rationale, and project description from a final implementation design. The current `PROJECT_PROPOSAL_DRAFT.md` is internal technical background and must be shortened/reframed where it conflicts with the no-solution instruction. Ask the owner/supervisor about the open decisions above before making claims about approval or compliance.
