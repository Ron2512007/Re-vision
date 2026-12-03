# Official Project Requirements: Working Summary

This is an English working summary of the two Hebrew Ministry of Education documents supplied for the K14 Software Engineering final project, questionnaire 714918. The original PDFs are authoritative; use this summary to navigate them, not as a substitute for checking the relevant Hebrew clauses with the supervisor.

## Official source files

- `.demo-assets/requirements/project-criterias-K14-714918.pdf` — assessment rubric for the project book and oral exam.
- `.demo-assets/requirements/procedure-for-project-K14 (1).pdf` — project procedure, proposal fields, project-track requirements, final-book contents, and formatting.

## Proposal versus final project book

The procedure separates the **project proposal** from the later **final project book**. For the proposal, the form on page 7 asks for the algorithmic problem, relevant algorithms and rationale, project description, theoretical background, main processes, technology, database, future development, timetable, and supervisor details. It explicitly says to define the problem and not present how the problem will be solved. Therefore the detailed implementation plan in `PROJECT_PROPOSAL_DRAFT.md` is useful internal background, but it should not be copied wholesale into a proposal submitted under this form. If the supervisor expects a different deliverable, confirm that before drafting.

The final project book has a much larger structure (procedure, pages 8–10), including the approved proposal, abstract, problem and success measures, literature, algorithms/pseudocode, data design, architecture, information security, machine-learning process where applicable, UML/use cases, tests, conclusions, future work, bibliography, and appendices. Its formatting rules (David or Arial body text up to size 12, headers/footers, specified title-page details, and an automatic table of contents) apply to that book. Do not automatically treat them as requirements for the shorter proposal PDF.

## Project requirements that affect this topic

The project procedure allows a machine-learning track and/or an advanced algorithmic-engineering track. The corresponding expectations include:

- Document data collection, preparation, analysis, reliability, and possible bias; model training, tuning, performance monitoring, error analysis, and evaluation.
- Describe a layered architecture (at least interface, logic, and data), appropriate OOP/design choices, security considerations, and system performance/load. For the machine-learning track, the procedure calls for deployment across at least two logically connected machines in a pipeline, or a sufficiently complex single-machine architecture with more than one output; it excludes a simple multi-label setup.
- For the advanced algorithmic-engineering track, study existing approaches, compare alternatives (including SWOT where requested), use suitable advanced algorithms/data structures, and implement/adapt/improve the core algorithm rather than relying only on a library implementation. The procedure also calls for an asynchronous or parallel response to the problem.
- The rubric requires either two programming languages with functional integration between them, or at least one compiled language. A Python-only prototype does not establish this requirement.
- The rubric penalizes library-only core implementation without white-box work and identifies mismatch with the approved proposal, inability to explain the core algorithm, and insufficient documentation as serious issues.

## Current project status and open compliance questions

These are gaps to discuss with the student and supervisor, not claims that the project has already failed or been approved:

1. The prototype is Python-only and calls OpenCV's HOG and SVM implementations. The supplied requirements call for a compiled language or integrated two-language implementation and substantial white-box/core-algorithm work. The current prototype alone does not demonstrate those requirements.
2. The intended two independent car/pedestrian classifiers may be relevant to the multiple-output machine-learning option, but the required deployment/pipeline or complex single-machine architecture has not been designed or approved.
3. The planned full-frame detector, pedestrian model, application, asynchronous/parallel processing, security work, and end-to-end evaluation are not implemented yet.
4. The draft describes full-frame boxes, while the measured result is only crop classification. Keep that distinction explicit.
5. The exact approved project scope and project track must be checked against the student's approved proposal. The official procedure says a mismatch with the approved proposal can be a failing condition.

Do not hide these points in a submission PDF or claim that the current prototype meets them. Ask which implementation changes are planned and what the supervisor has approved. If no answer is available, label the items as unresolved decisions or planned work.

## Assessment overview

The rubric assigns 25% to the project book and 75% to the oral exam. It assesses the problem and domain, theoretical background, selected strategy and its justification, architecture, independent learning, algorithms/data structures, UML/use cases, documentation, explanation of the project, and a working program. The full score allocations and oral-exam penalties are in the original rubric PDF.

## Practical instructions for an LLM

- Read both original PDFs, this summary, and `PROMPT_FOR_CLAUDE.md` before drafting.
- Treat the original Hebrew documents as controlling where this summary or a project draft differs.
- The requested artifact is a **project proposal**, unless the owner says otherwise. Do not silently turn it into a final project book.
- The supplied proposal draft includes solution details that may conflict with the proposal form. Recast the submission around the problem, relevant prior algorithms, rationale, project description, and required fields; do not present an unapproved implementation as settled.
- Do not invent student, institution, supervisor, approval, deadline, data-license, architecture, implementation, or measurement facts.
