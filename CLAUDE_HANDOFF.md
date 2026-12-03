# Claude Handoff: Re-vision Project Proposal

## Start here

Use `PROMPT_FOR_CLAUDE.md` as the ready-to-send prompt. It points Claude to the authoritative requirements, the actual project status, conflicts in older drafts, missing decisions, and the expected PDF deliverable. `PROJECT_FILE_GUIDE.md` maps the repository.

## Source-of-truth order

1. The official Hebrew requirement PDFs under `.demo-assets/requirements/` control submission requirements.
2. `PROJECT_REQUIREMENTS_SUMMARY.md` is an English navigation summary; consult the original PDFs for exact interpretation.
3. `car_classifier.py`, `setup_demo.py`, `results/classification_metrics.json`, and `README.md` establish implementation facts and measured results.
4. `PROJECT_OVERVIEW.md` and this handoff describe the intended system and mark current limitations.
5. `PROJECT_PROPOSAL_DRAFT.md` is a technical working draft with solution details; `proposal_plan.md` records the current scope and unresolved decisions. Neither establishes supervisor approval or is automatically submission-ready.
6. `.demo-assets/proposals/` contains sample project documents only; do not copy their content or identity details.

## Project facts

The idea is a still-image computer-vision project about cars and pedestrians. The current prototype is only a Python/OpenCV HOG and linear-SVM classifier that labels a supplied crop `Car` or `No car`. It trained on 840 UIUC crops and classified 209/210 held-out crops correctly: 109/110 car crops and 100/100 no-car crops. This does not establish full-image detection, bounding-box accuracy, pedestrian performance, or processing speed.

The full-frame detector, pedestrian classifier, interface, deployment architecture, concurrency, security work, and scene-level evaluation remain planned. Treat the current project as an early prototype, not a completed system.

## Requirements that need an explicit decision

The official documents describe requirements that the current implementation does not demonstrate: a compiled language or two integrated programming languages, meaningful white-box implementation/adaptation of the core algorithm, and a qualifying machine-learning deployment architecture. The machine-learning track specifically calls for a deep-learning model and understanding of forward propagation, backpropagation, and loss; HOG plus SVM does not meet that requirement by itself. It also specifies a pipeline across two logically connected machines or a sufficiently complex single-machine design with multiple outputs. The advanced algorithmic-engineering track calls for async/parallel processing and attention to security, architecture, and performance.

Do not claim compliance or invent planned changes. Ask the project owner which track and scope were approved and what implementation changes are planned; if unknown, flag each as unresolved for supervisor confirmation.

## Proposal-specific caution

The procedure's proposal section says to define the algorithmic problem and discuss relevant algorithms/rationale without presenting the solution. The existing proposal draft goes much further into detailed solution steps. For the requested proposal PDF, follow the official procedure and use the draft only as background. Do not silently prepare the final project book instead.

Personal/formal details, language, deadline, timetable, institution fields, and supervisor information may be missing. Ask for them in one grouped question or leave explicit placeholders. Never invent names, IDs, signatures, approvals, or results.
