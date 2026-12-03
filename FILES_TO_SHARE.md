# Files to Share with Another LLM

For a useful understanding and continuation, share these project files:

## Required context and source
- `CLAUDE_HANDOFF.md` — focused instructions and a ready prompt for creating the proposal PDF with Claude.
- `PROMPT_FOR_CLAUDE.md` — copy-ready prompt for the collaborator's Claude.
- `PROJECT_REQUIREMENTS_SUMMARY.md` — English working summary of the official K14 requirements; original Hebrew PDFs control.
- `HANDOFF.md` — consolidated idea, algorithm, implementation status, evaluation plan, and continuation guidance.
- `PROJECT_OVERVIEW.md` — full system proposal and detection algorithm.
- `PROJECT_PROPOSAL_DRAFT.md` — technical working draft and reference list; use as background and reshape to the official proposal rules.
- `proposal_plan.md` — current proposal planning notes, evidence, and unresolved decisions.
- `README.md` — setup, commands, and current baseline result.
- `car_classifier.py` — implemented training and prediction code.
- `setup_demo.py` — data preparation script.
- `requirements.txt` — dependencies.

## Reproducibility and current outputs
- `data/` — prepared labeled dataset and split metadata.
- `results/car_classifier.xml` — trained car SVM.
- `results/classification_metrics.json` — saved metrics and experiment details.
- `results/dataset_preview.png` — sample data/result preview.

## Original project material and downloaded sources
- `.demo-assets/requirements/` — official K14 project criteria and procedure supplied by the project owner.
- `.demo-assets/proposals/` — original proposal PDFs and extracted text/images; useful if the next LLM needs to refer to the supplied examples.
- `.demo-assets/CarData.tar.gz` and `.demo-assets/DC-ped-dataset_base.tar.gz` — locally saved source dataset archives, if data-source details or reproduction are needed.

The prepared dataset under `data/` has 1,051 files. The `.demo-assets/` directory includes source archives, example proposals, and the two official requirement PDFs. Share the repository itself (or a clone of it) to include these materials; the local `.venv/` and `__pycache__/` folders are intentionally excluded.

Do not send `.venv/` or `__pycache__/`; they are machine-specific generated files and are not needed to understand or rebuild the project. Never share credentials or access tokens.
