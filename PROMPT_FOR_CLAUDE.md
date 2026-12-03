# Prompt for a Friend's Claude

Copy the prompt below into Claude after sharing this repository.

Repository: [Ron2512007/Re-vision](https://github.com/Ron2512007/Re-vision)

---

You are helping me prepare my K14 Software Engineering project proposal. Read the repository before drafting, especially:

1. `PROJECT_REQUIREMENTS_SUMMARY.md` and both original Hebrew PDFs under `.demo-assets/requirements/`.
2. `CLAUDE_HANDOFF.md` and `PROJECT_FILE_GUIDE.md`.
3. `PROJECT_PROPOSAL_DRAFT.md`, `proposal_plan.md`, `PROJECT_OVERVIEW.md`, and `HANDOFF.md`.
4. `README.md`, `car_classifier.py`, `setup_demo.py`, `results/classification_metrics.json`, and the sample result image to verify what is actually implemented.

## What I need

Prepare a clear, professional PDF of the **project proposal**, using the official proposal form/instructions in the procedure PDF. Do not make a final project book unless I explicitly change the request. Save the PDF and an editable source file under `results/`. Use the language required by my institution; ask me if the repository does not make that clear.

## Requirements and source-of-truth order

- The original Ministry of Education PDFs are the controlling requirements. If a project draft conflicts with them, follow the official documents and flag the conflict.
- The proposal instructions say to define the algorithmic problem and discuss relevant algorithms/rationale without presenting the solution. The current proposal draft contains detailed proposed solution steps; treat it as background, not text to copy unchanged. If the boundary between required algorithm discussion and a prohibited solution description is unclear, ask me or tell me what must be confirmed with my supervisor.
- The procedure says the machine-learning track requires building/training a deep-learning model and understanding forward propagation, backpropagation, and loss computation. The current HOG/linear-SVM baseline is not deep learning. Do not present it as meeting the machine-learning-track requirement; ask which track and model plan were approved.
- The procedure gives December 15 as the proposal deadline for the relevant school year and requires proposal signatures/declaration paperwork. Ask me to confirm the actual deadline and which signed forms are required for my submission.
- The current project idea is still-image car and pedestrian detection. The measured implementation is only a Python/OpenCV HOG plus linear-SVM car/no-car crop classifier. It trained on 840 UIUC crops and classified 209 of 210 held-out crops correctly (109/110 car crops and 100/100 no-car crops). This is crop-level evidence only. Pedestrian detection, full-frame localization, bounding boxes, user interface, multi-machine/complex deployment, async/parallel processing, and full-frame speed results are not implemented.
- `requirements.txt` pins OpenCV 4.12.0.88. Treat the checked-in 209/210 metrics as the recorded baseline for that pinned setup. If a rerun using another OpenCV version produces a different score, label it as a separate experiment and preserve its environment and metrics; do not silently replace the recorded baseline.
- The official requirements raise unresolved design/compliance questions: the prototype is Python-only and relies on OpenCV for HOG/SVM; the requirements call for a compiled language or two integrated languages and meaningful white-box/core-algorithm implementation. The machine-learning deployment/pipeline or qualifying multi-output architecture also has not been demonstrated. Do not claim these requirements are met. Ask what changes are planned and what scope/track the supervisor approved; otherwise state them as open decisions.
- Confirm that the proposed scope matches the approved project proposal. Do not invent that approval exists.
- The sample project PDFs in `.demo-assets/proposals/` are examples only. Do not copy their text, names, identities, or facts.

## Proposal content

Follow the fields listed in the official proposal procedure, including the problem definition, relevant algorithms and rationale, project description, theoretical background, main processes appropriate to the selected project track, technology, database if applicable, future development, timetable, and supervisor/formal details. Include only what belongs in a proposal; do not add final-book chapters just because the procedure lists them for the eventual project book.

Keep implemented results separate from planned work. State the crop result with its exact denominator and limitations. Do not invent student or ID details, institution name/code, supervisor, signatures, deadline, computer, speed target, approvals, licenses, datasets, architecture, or outcomes. First ask me one concise, grouped set of questions for any required missing personal/formal details, proposal language, approved scope/track, planned compliance changes, and timetable. If I do not know an item, leave a clearly marked placeholder or list it for supervisor confirmation; never guess.

Use the references already in the draft only after checking that each directly supports the associated statement. Distinguish verified facts, proposal, and unresolved decisions. Keep language understandable and avoid unsupported claims.

Before delivering, check the PDF pages, text, tables, references, and Hebrew/English rendering if applicable. Provide the editable source alongside the PDF and a short note listing any fields or supervisor decisions still unresolved.

---
