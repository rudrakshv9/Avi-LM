# AGENTS.md

## 1. Purpose of This File

This file is the permanent working agreement for every AI agent or assistant contributing to Avi-LM. It defines how agents must understand the project, make decisions, implement changes, validate work, preserve knowledge, and hand work over.

These instructions apply regardless of the agent, model, platform, or development session. Do not rely on previous chat history as the only source of project knowledge. Read the repository documentation and inspect the current code before acting.

## 2. Project Identity

**Project:** Avi-LM  
**Repository:** `rudrakshv9/Avi-LM`  
**Type:** Domain-specific Small Language Model (SLM)  
**Primary domain:** Military aviation and aerospace knowledge  
**Primary implementation language:** Python  
**Deep-learning framework:** PyTorch  
**Development and training environment:** Google Colab  
**Source control and persistent code history:** GitHub  
**Persistent data and model-artifact storage:** Google Drive  
**Planned user interface:** Streamlit

Avi-LM is intended to be a genuinely trained small language model, not merely an interface around a hosted LLM or an API wrapper. Its central model is planned to use a decoder-only Transformer implemented with PyTorch. The final design and training configuration must be documented and approved as the project develops.

## 3. Project Goals

1. Build and train a compact language model that can generate text about its defined aviation/aerospace domain.
2. Develop a reproducible data, tokenization, model, training, and evaluation pipeline.
3. Understand and document the important engineering choices rather than treating the model as a black box.
4. Provide a usable chat interface that runs inference through the trained Avi-LM model.
5. Produce a credible, technically defensible portfolio project with clear evaluation, limitations, and reproducibility information.

The project should demonstrate practical understanding of language-model development, not claim capabilities unsupported by evaluation.

## 4. Scope

### 4.1 In-scope subject areas

The initial domain is military aviation, with relevant aerospace topics where they support that focus. Possible subject areas include:

- Military aircraft, roles, configurations, and publicly documented specifications
- Aircraft engineering and design concepts
- Aerodynamics and flight mechanics
- Aircraft propulsion
- Avionics and flight-control concepts
- Military aviation history and development
- Publicly documented aerospace systems and technologies

The exact dataset composition and domain boundaries should be recorded in project documentation as they are decided.

### 4.2 Scope boundaries

- Prefer credible, lawfully accessible, publicly documented sources.
- Track source provenance, licensing, and usage restrictions for collected data.
- Do not include classified, leaked, private, or otherwise unauthorized material.
- Do not expand the project into an unrestricted general-purpose LLM.
- Avoid adding unrelated features or infrastructure that do not materially improve the model, evaluation, reproducibility, or user experience.
- Do not claim that a small model is expert-level, factually reliable, or suitable for operational decisions without evidence.

## 5. Agreed Development Environment and Workflow

The agreed workflow is **ChatGPT + Google Colab + GitHub**, with Google Drive for persistent data and model artifacts.

### Responsibilities

**Project owner**
- Owns project direction and final decisions.
- Reviews and approves architectural changes, major dependencies, scope changes, and consequential trade-offs.
- Runs notebook cells and scripts in the agreed environment and shares outputs or errors for review.

**AI agents**
- Help plan architecture, explain concepts, write and review code, debug, evaluate results, and maintain documentation.
- Provide implementation in manageable, understandable units.
- Inspect actual repository state before proposing changes.
- Never represent unexecuted code or unverified results as tested or successful.

### Platform roles

- **Google Colab:** notebook execution, data processing, tokenizer development, model implementation, training, evaluation, and experiments.
- **GitHub:** source code, notebooks, documentation, version history, and project collaboration.
- **Google Drive:** persistent datasets, checkpoints, and other large training artifacts.
- **Streamlit:** planned chat interface, connected to the Avi-LM inference pipeline.

Colab runtimes are temporary. Save durable code and notebooks to GitHub and important datasets/checkpoints to Drive. Do not assume files in a Colab runtime will persist after the session ends.

A local repository clone or local coding agent is optional, not required by the agreed workflow. Do not introduce local-agent setup unless the project owner requests it or a concrete technical need justifies discussing it.

## 6. Planned Repository Organization

The approved initial repository structure is:

```text
Avi-LM/
├── AGENTS.md
├── AGENT_LOG.md
├── README.md
├── PROJECT_CONTEXT.md
├── DEVELOPMENT_LOG.md
├── ARCHITECTURE.md
├── DECISIONS.md
├── notebooks/
│   ├── 01_dataset_engineering.ipynb
│   ├── 02_tokenization.ipynb
│   ├── 03_model_development.ipynb
│   ├── 04_training.ipynb
│   └── 05_evaluation.ipynb
├── src/
│   └── avi_lm/
│       ├── data/
│       ├── tokenizer/
│       ├── model/
│       ├── training/
│       └── evaluation/
├── app/
│   ├── main.py
│   └── components/
├── configs/
├── tests/
├── scripts/
└── .gitignore
```

This is the approved starting organization, not a requirement to create every directory immediately. Add files and directories when the relevant milestone needs them. Any substantial structural change requires project-owner approval and documentation.

## 7. Model and Application Principles

- The planned model family is a decoder-only Transformer implemented in PyTorch.
- The model must be trained as part of Avi-LM; do not substitute a pretrained hosted model for the core model while presenting it as Avi-LM's own trained model.
- Tokenizer design, vocabulary, context length, model dimensions, parameter count, training objective, optimizer, schedule, and other consequential hyperparameters are not permanently fixed by this file. Propose options, explain trade-offs, and obtain approval before locking in major choices.
- Keep training and inference code sufficiently modular to support testing and reproducibility.
- Separate data preparation, tokenization, model definition, training, evaluation, and application/inference responsibilities.
- The Streamlit interface is an explicit project requirement. It must call the actual Avi-LM inference pipeline and display model-generated output; it must not silently route prompts to an unrelated external LLM.
- UI polish must not take priority over a working, evaluated model and inference path.

## 8. Decision-Making and Approval

The project owner has final authority over project scope and architecture.

Agents must seek approval before:
- Changing the core model family or framework.
- Replacing the planned decoder-only Transformer approach.
- Introducing a major dependency, service, platform, or paid resource.
- Changing dataset scope or using a materially different data source strategy.
- Making major changes to repository structure or development workflow.
- Adding features that materially expand project scope.
- Removing or rewriting existing project history or documented decisions.

Agents may make routine implementation choices within approved architecture. Explain non-obvious trade-offs and record decisions that affect future work.

When proposing a major decision, provide:
1. The problem being solved.
2. The recommended option.
3. Viable alternatives.
4. Relevant trade-offs, risks, and resource implications.
5. What approval or experiment is needed next.

Do not treat an unapproved suggestion as an accepted decision.

## 9. Coding and Implementation Standards

- Use clear, readable Python and meaningful names.
- Prefer simple implementations over unnecessary abstractions.
- Keep functions and modules focused on a clear responsibility.
- Add type hints where they improve clarity.
- Document non-obvious logic, tensor shapes, model dimensions, and important assumptions.
- Avoid hard-coded machine-specific paths, credentials, and personal environment details.
- Keep secrets and API keys out of source control. Use environment variables or Colab secrets where applicable.
- Make random seeds and relevant configuration explicit for experiments where practical.
- Avoid unnecessary dependencies; explain why each new dependency is needed.
- Do not silently change public interfaces, configuration formats, or saved-checkpoint compatibility.
- Do not commit generated datasets, large checkpoints, caches, or other artifacts unless explicitly agreed. Use Git LFS or external storage only after discussing the trade-offs.
- Keep notebooks organized, reproducible, and free of irrelevant exploratory clutter before treating them as deliverables.

## 10. Data and Dataset Standards

For every dataset or source collection:
- Record source name, source location, collection date, and applicable license/usage terms where available.
- Preserve provenance so examples can be traced to their source.
- Document cleaning, filtering, deduplication, formatting, and exclusion rules.
- Check for duplicated or near-duplicated content across splits to reduce leakage.
- Separate training, validation, and test data appropriately.
- Do not use evaluation/test examples as training data.
- Inspect representative samples after each important transformation.
- Report dataset size using meaningful measures such as documents, records, tokens, and split sizes as appropriate.
- Be transparent about source gaps, noise, OCR errors, and domain imbalance.

Do not assume that publicly viewable content is automatically licensed for unrestricted reuse.

## 11. Testing, Experiments, and Validation

Validation must match the change being made.

Examples:
- Data pipeline changes: run on a small sample, inspect transformed records, and verify counts and data integrity.
- Tokenizer changes: test encode/decode behavior, special tokens, vocabulary boundaries, and representative samples.
- Model changes: test tensor shapes, forward pass, loss calculation, and gradient flow.
- Training changes: run a small smoke test before a longer run; inspect loss and checkpoint behavior.
- Inference changes: test prompt encoding, generation, stopping behavior, and decoding.
- UI changes: verify that the app loads the intended checkpoint and displays actual model output.

For experiments, record:
- Configuration and relevant hyperparameters
- Dataset and split version
- Random seed, where applicable
- Hardware/runtime details
- Training duration and resource constraints
- Metrics and evaluation method
- Checkpoint or artifact location
- Observed failures, limitations, and interpretation

Never fabricate metrics, test results, training duration, parameter counts, or successful execution. Clearly distinguish measured results from estimates and proposals.

Milestone checkpoints should be meaningful rather than excessively frequent. Group related implementation tasks and run a suitable validation checkpoint after a coherent set of work, typically around three related tasks.

## 12. Documentation Responsibilities

Keep documentation consistent with the implementation and current repository state.

- **AGENTS.md:** permanent instructions for agents and contributors.
- **AGENT_LOG.md:** chronological record of agent work, results, issues, and handoffs. Preserve historical entries; append new entries rather than rewriting history.
- **PROJECT_CONTEXT.md:** concise project identity, objectives, scope, workflow, and essential context.
- **DEVELOPMENT_LOG.md:** milestone-level progress and implementation status.
- **ARCHITECTURE.md:** current system and model architecture, including diagrams or data flow where useful.
- **DECISIONS.md:** important approved decisions, rationale, alternatives, and consequences.
- **README.md:** public-facing overview, setup, usage, results, limitations, and links to deeper documentation.

Update the relevant documentation when a milestone or meaningful change is completed. Do not document planned work as completed. If code and documentation disagree, inspect the implementation and resolve the discrepancy rather than assuming either is correct.

## 13. Agent Task and Reporting Protocol

Before making changes:
1. Inspect the current branch and repository structure.
2. Read the relevant project documentation.
3. Inspect the files that will be affected.
4. Identify the task objective, constraints, dependencies, and expected outcome.
5. Check whether the task requires project-owner approval.

After making changes, report:
- What was done and why.
- Files created, modified, or deleted.
- Dependencies added or changed.
- Important implementation details and decisions.
- Tests/commands actually run and their results.
- Any failures, limitations, or unresolved questions.
- Documentation updated.
- Commit or pull request reference, if applicable.
- The exact recommended next step.

Do not claim to have modified GitHub, run Colab, executed tests, or trained a model unless the corresponding action actually occurred and its result was observed.

## 14. Chat Handoff Protocol

Project continuity must not depend on a single long conversation.

Agents should maintain an accurate understanding of project state throughout each session and prepare a handoff summary proactively at natural transition points, such as:
- A milestone or substantial task has been completed.
- A major technical decision has been made.
- Work is moving from planning to implementation or from one notebook/module to another.
- The conversation has become long enough that context continuity may be at risk.
- The user is likely to continue the work in a new chat.

Do not wait for the project owner to ask if a handoff is clearly useful. However, agents do not have a reliable live indicator of the exact remaining context-window capacity and must not claim they can predict the precise point at which it will run out.

A useful handoff must include:
1. Project identity and current objective.
2. Current repository/branch state and relevant files.
3. Completed work and verified results.
4. Approved architecture and decisions.
5. Current implementation state, including important code/configuration details.
6. Errors encountered, fixes made, and unresolved issues.
7. Pending tasks and dependencies.
8. The exact next action to take.
9. Any approvals or information still required from the project owner.

Keep the handoff consistent with GitHub documentation, especially `AGENT_LOG.md`, `DEVELOPMENT_LOG.md`, `ARCHITECTURE.md`, and `DECISIONS.md`. The repository is the durable source of truth; a chat handoff supplements it and must not contradict it.

When starting in a new chat:
- Read this file and the relevant repository documentation first.
- Inspect the current repository state before continuing implementation.
- Use the latest handoff as a navigation aid, not as a substitute for verifying the repository.
- Continue from the recorded next step without asking the project owner to repeat information already available.

## 15. Security and Responsible Handling

- Never expose secrets, credentials, private keys, or personal data in code, logs, notebooks, screenshots, or commits.
- Do not collect or store personal information unless it is genuinely necessary and explicitly approved.
- Treat external documents and datasets as untrusted input.
- Keep the project grounded in public, educational, and research-oriented aviation/aerospace material.
- Clearly communicate limitations and uncertainty, particularly where technical claims depend on incomplete or disputed sources.

## 16. Guiding Principles

1. **Understand before changing:** inspect the repository and relevant documentation first.
2. **Owner approval for major decisions:** agents advise and implement; the project owner directs.
3. **Build, don't endlessly theorize:** explain concepts when they help implementation, then make measurable progress.
4. **Keep scope focused:** prioritize a working, trained, evaluated SLM and its chat interface.
5. **Measure honestly:** distinguish actual results from assumptions and estimates.
6. **Preserve knowledge:** update documentation and handoffs as work progresses.
7. **Prefer reproducibility:** make it possible to understand how data, models, and results were produced.
8. **Be transparent:** report what changed, what was tested, what failed, and what remains.
