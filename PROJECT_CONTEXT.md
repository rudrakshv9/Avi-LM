# Avi-LM — Project Context

## 1. Project Overview

**Avi-LM** is a planned domain-specific Small Language Model (SLM) focused primarily on military aviation and related aerospace knowledge.

The project aims to build and train a compact language model, rather than simply connect a chat interface to a hosted general-purpose LLM. The planned core model is a decoder-only Transformer implemented in PyTorch. The model, data pipeline, training process, and evaluation will be developed as part of this project.

**Repository:** https://github.com/rudrakshv9/Avi-LM  
**Owner:** rudrakshv9  
**Primary language:** Python  
**Deep-learning framework:** PyTorch  
**Experimentation and training:** Google Colab  
**Version control and project records:** GitHub  
**Persistent datasets and model artifacts:** Google Drive  
**Planned chat interface:** Streamlit

This document captures durable project context. Detailed working rules belong in `AGENTS.md`; current technical design belongs in `ARCHITECTURE.md`; approved choices belong in `DECISIONS.md`.

## 2. Objectives

The project has five main objectives:

1. Build a compact language model that learns to generate text in the military aviation and aerospace domain.
2. Develop a reproducible pipeline for dataset engineering, tokenization, model development, training, and evaluation.
3. Understand and explain the engineering choices behind the model rather than treating it as a black box.
4. Provide a dedicated chat interface that sends prompts to the trained Avi-LM model and displays its generated responses.
5. Present the work as a technically credible portfolio project, with transparent evaluation, limitations, and reproducibility information.

The project should prioritize a working and evaluated model over unnecessary infrastructure or interface polish.

## 3. Domain and Scope

The initial focus is military aviation. Related aerospace subjects may be included where they support that focus.

Potential subject areas include:

- Military aircraft, roles, configurations, and publicly documented specifications
- Aircraft engineering and design concepts
- Aerodynamics and flight mechanics
- Aircraft propulsion
- Avionics and flight-control concepts
- Military aviation history and aircraft development
- Publicly documented aerospace systems and technologies

The precise dataset composition, source list, and domain boundaries remain to be established during dataset engineering.

### Scope constraints

- Use credible, lawfully accessible, publicly documented material.
- Track source provenance and applicable licensing or usage restrictions.
- Exclude classified, leaked, private, or unauthorized material.
- Keep the project domain-specific; do not turn it into an unrestricted general-purpose LLM.
- Do not claim factual reliability or expert-level capability beyond what evaluation demonstrates.
- Avoid scope expansion that does not materially improve the model, evaluation, reproducibility, or user experience.

## 4. Intended System

The planned system consists of these major components:

1. **Dataset engineering:** collect, inspect, clean, deduplicate, structure, and split domain-relevant text.
2. **Tokenizer:** develop or select a tokenizer appropriate for the dataset and model; the final approach is not yet decided.
3. **Language model:** implement a decoder-only Transformer using PyTorch.
4. **Training pipeline:** train the model and save reproducible configurations and checkpoints.
5. **Evaluation:** measure language-model performance and inspect generated samples, limitations, and domain behavior.
6. **Inference pipeline:** load a trained checkpoint, encode prompts, generate tokens, and decode responses.
7. **Chat application:** provide a Streamlit interface connected to the Avi-LM inference pipeline.

The intended interaction is:

`User → Streamlit Chat UI → Inference Pipeline → Avi-LM Transformer → Generated Response`

The Streamlit application is an explicit requirement. It is only the interface; the trained Avi-LM model must generate the responses. The interface should be developed after a working inference path is available.

## 5. Agreed Development Workflow

The project will use **ChatGPT + Google Colab + GitHub**, with Google Drive for persistent storage.

| Platform | Responsibility |
| --- | --- |
| ChatGPT | Architecture discussions, explanations, code assistance, debugging, reviews, and project documentation |
| Google Colab | Executing notebooks, data processing, tokenizer/model development, training, and evaluation |
| GitHub | Source code, notebooks, documentation, and version history |
| Google Drive | Persistent datasets, model checkpoints, and large experiment artifacts |
| Streamlit | User-facing chat interface for the trained model |

The project owner and assistant will agree on architectural decisions before implementation. Code should be delivered in manageable notebook cells or focused sections so it can be understood, executed, and debugged incrementally.

A local repository clone is optional and is not required for the current workflow. Colab runtimes are temporary, so durable notebooks and code must be saved to GitHub, while important datasets and checkpoints must be saved to Drive.

## 6. Approved Starting Repository Layout

The following initial structure has been approved:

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

This is the approved target organization, not a requirement to create all folders and empty files immediately. Add them as the corresponding work begins.

## 7. Current Learning and Implementation Position

The project owner has studied the foundational sequence leading to Transformer language models, including RNNs, LSTMs, GRUs, encoder-decoder models, attention, self-attention, Q/K/V, causal masking, and decoder-only Transformer architecture.

The current direction is to begin project implementation and learn additional details as they become necessary. Avoid extending theory study indefinitely before making practical progress.

No dataset, tokenizer, model configuration, training run, evaluation result, or working chat application has yet been established in the repository. These are future milestones, not completed capabilities.

## 8. Technical Decisions Still Open

The following choices require investigation, experiments, and/or explicit approval before being treated as final:

- Dataset sources, collection strategy, licensing, and target dataset size
- Dataset format, cleaning rules, and train/validation/test split strategy
- Tokenizer type, vocabulary size, and special-token design
- Context length and sequence preparation
- Transformer dimensions, number of layers and attention heads, and parameter budget
- Training objective, optimizer, learning-rate schedule, batch strategy, and training duration
- Evaluation datasets, metrics, and qualitative review method
- Checkpoint format and inference configuration
- Streamlit interface details and generation controls

Do not invent final values for these decisions. Record approved outcomes and their rationale in `DECISIONS.md`, and keep the current design in `ARCHITECTURE.md`.

## 9. Success Criteria

Avi-LM should not be considered complete merely because a Transformer class or chat page exists. A credible project should demonstrate:

- A documented and traceable domain dataset.
- A functioning tokenizer and tested preprocessing pipeline.
- A PyTorch decoder-only Transformer with verified tensor shapes, forward pass, loss, and gradient flow.
- A reproducible training process with saved checkpoints and recorded configurations.
- Evaluation using documented methods, with honest reporting of results and limitations.
- A working inference pipeline that loads the trained Avi-LM checkpoint.
- A Streamlit chat interface that uses that inference pipeline.
- Clear setup, usage, architecture, and evaluation documentation.

Exact quantitative performance targets should be defined only after dataset and compute constraints are understood and baseline experiments are available.

## 10. Continuity and Handoffs

Project knowledge must persist beyond individual ChatGPT conversations.

Agents should follow the Chat Handoff Protocol in `AGENTS.md`: prepare useful handoff summaries proactively at natural transition points, record verified progress in the repository, and identify the exact next action. A chat summary supplements repository documentation; it does not replace it.

At the start of a new session, inspect the current repository and relevant documentation before continuing. Do not ask the project owner to repeat information already preserved in the repository or the latest handoff.

## 11. Current Repository Status

**Last updated:** 2026-12-17

The public GitHub repository `rudrakshv9/Avi-LM` exists, and its default branch is `main`.

The following root-level files are present:

- `README.md`
- `LICENSE`
- `.gitignore`
- `AGENTS.md`
- `AGENT_LOG.md`
- `PROJECT_CONTEXT.md`
- `DEVELOPMENT_LOG.md`
- `ARCHITECTURE.md`
- `DECISIONS.md`

The documentation foundation is in place: contributor/agent instructions, project context, planned architecture, approved decision records, milestone history, and task-level agent activity history.

The approved target directories and implementation components (including notebooks, `src/avi_lm/`, `app/`, `configs/`, `tests/`, and `scripts/`) have not yet been established as working implementation. No dataset, tokenizer, model, training run, evaluation result, checkpoint, inference pipeline, or Streamlit application has been implemented or verified.

**Current phase:** preparing to begin dataset engineering. The next work is to investigate candidate public sources and their usage terms, then propose an initial corpus schema and collection plan for project-owner review before collecting data.

Update this section as repository state changes. Do not leave historical status statements presented as current facts after they become outdated.
