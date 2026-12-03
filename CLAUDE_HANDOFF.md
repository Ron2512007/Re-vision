# Claude Handoff: Re-vision Project Proposal PDF

## Goal

Create a polished, submission-ready PDF project proposal for **Re-vision: An Intelligent Computer Vision System for Vehicle and Pedestrian Detection Using Selective Image-Region Processing**. Use the project documents and assets in this repository as the source of truth. Put the finished PDF in `results/` and include an editable source file if the chosen authoring tool supports one.

Start with `PROJECT_PROPOSAL_DRAFT.md` for the proposal content. Use `PROJECT_OVERVIEW.md` and `proposal_plan.md` to clarify the intended workflow, algorithm, evaluation, and unresolved decisions. Read `HANDOFF.md` for the distinction between the current prototype and planned system. `README.md` records how to reproduce and inspect the current baseline.

For a folder-by-folder map of the repository, see `PROJECT_FILE_GUIDE.md`.

## Project in brief

The intended system processes a still image and detects cars and pedestrians. It should draw a labeled bounding box for each object, report each box as `(x, y, width, height)` in original-image pixels, answer whether each class is present, and report processing time. The planned initial approach is two separate class-specific HOG plus linear SVM classifiers, with multi-scale sliding-window scanning and non-maximum suppression.

The repository currently contains only an early **car crop classifier**. It uses 100×40 grayscale UIUC car/no-car crops, resized to 96×40 for HOG, and an OpenCV linear SVM. The fixed seed-42 split has 840 training crops and 210 test crops. The saved result is 209/210 correct (99.52% accuracy): 109/110 car crops correct and 100/100 no-car crops correct. This is a crop-classification result, not evidence of full-image localization or pedestrian detection. No pedestrian classifier, bounding-box detector, graphical demo, or full-frame timing evaluation is implemented yet.

## Repository materials

- `PROJECT_PROPOSAL_DRAFT.md`: primary proposal draft and references.
- `PROJECT_OVERVIEW.md`: intended system behavior, architecture, and evaluation plan.
- `proposal_plan.md`: proposal outline and remaining choices.
- `HANDOFF.md`: implementation status and technical continuation notes.
- `README.md`: setup commands and current baseline summary.
- `car_classifier.py`, `setup_demo.py`, `requirements.txt`: implementation and reproducibility details.
- `data/uiuc/`: prepared labeled data: 550 car crops, 500 no-car crops, and `labels.csv` with the fixed split.
- `results/`: trained crop classifier, recorded metrics, and a preview image.
- `.demo-assets/proposals/`: supplied example proposal PDFs, extracted text, selected page images, and inspection notes. These are examples for understanding the assignment and document presentation; do not treat their project claims as facts about Re-vision.
- `.demo-assets/CarData.tar.gz`: cached UIUC source archive used by the data-preparation script.
- `.demo-assets/DC-ped-dataset_base.tar.gz`: supplied Daimler pedestrian dataset archive for planned future work; a pedestrian model has not been built from it.

All files in `data/` and `.demo-assets/` are already tracked by Git. The virtual environment and Python bytecode cache are local generated files and are not part of the handoff.

## PDF content and accuracy requirements

1. Make the proposal readable as a standalone document. Include the problem and motivation, objectives or research question, user workflow, proposed method, data plan, evaluation plan, current prototype and preliminary result, milestones, expected outcome, limitations, and references.
2. Clearly label proposed work versus implemented work. In particular, do not describe the pedestrian detector, full-frame scanning, bounding boxes, interface, or speed results as completed.
3. Preserve the metric denominator and scope: 209/210 held-out **crops**, from a random split of UIUC source training crops. State that similar source frames may remain across the split and that performance on ordinary photographs is not established.
4. Keep the evaluation plan scene-separated for future full-frame testing. Describe box-level precision/recall/F1 and processing-time measurement as planned evaluation, not observed results.
5. Use and check the references already listed in the draft. Do not invent citations, authors, course details, names, dates, or results. If a required detail is missing and cannot be safely omitted, ask the project owner a short, specific question before finalizing.
6. Use the supplied proposal examples only as contextual guidance. Do not copy their text, identities, or project-specific facts into this proposal.
7. Use clear language and a consistent academic layout, with sensible headings, page numbers, readable figures/tables, and working references. Avoid decorative filler.

## Suggested delivery

- Final PDF: `results/Re-vision_Project_Proposal.pdf`.
- Editable source: save next to the PDF when practical, for example `results/Re-vision_Project_Proposal.docx` or the source format used to generate the PDF.
- Before delivery, verify that the PDF opens, pages are in order, text is selectable/searchable where possible, figures and tables are not clipped, and references are legible.

## Prompt to continue

> Read `CLAUDE_HANDOFF.md`, then create the project proposal PDF described here. Inspect the referenced documents and the current result files before writing. Keep implemented results separate from proposed features, use only supported facts, and ask me only for details that are necessary to satisfy the assignment or cannot be inferred safely. Save the finished PDF and editable source in `results/`.
