# Avi-LM

Avi-LM is a planned domain-specific Small Language Model (SLM) focused primarily on **military aviation and related aerospace knowledge**.

The goal is to build and train a compact language model from a documented domain corpus, using a **decoder-only Transformer implemented in PyTorch**. The project will include a reproducible data and training pipeline, an evaluation process, and a Streamlit chat interface connected to the trained Avi-LM model.

> **Project status (17 December 2026):** The project is currently in its planning and documentation stage. The repository contains project instructions, context, architecture plans, decision records, and development logs. Dataset engineering, tokenizer development, model implementation, training, evaluation, and the chat application have not yet been implemented.

## Planned Pipeline

1. **Dataset engineering** — identify suitable public sources, review usage rights, preserve provenance, clean and inspect text, and prepare dataset splits.
2. **Tokenization** — select or train a tokenizer and prepare model input sequences.
3. **Model development** — implement and test a decoder-only Transformer in PyTorch.
4. **Training** — train the model and preserve configurations and checkpoints.
5. **Evaluation** — measure model performance and inspect generated outputs and limitations.
6. **Inference and chat** — build an inference pipeline and connect it to a Streamlit interface.

The model's architecture details, tokenizer, corpus composition, and training configuration remain open and will be decided as the project progresses. Planned components are not presented as implemented capabilities.

## Development Workflow

The project uses **ChatGPT + Google Colab + GitHub**, with **Google Drive** for persistent datasets, checkpoints, and large artifacts.

- **Google Colab:** data processing, experiments, implementation, training, and evaluation.
- **GitHub:** source code, notebooks, documentation, and version history.
- **Google Drive:** persistent datasets and model artifacts.
- **Streamlit:** planned user-facing interface for the trained model.

## Data and Scope

The initial focus is military aviation, with related aerospace topics where they support that focus. The project will prioritize credible, lawfully accessible, publicly documented material and track source provenance and applicable usage restrictions. Classified, leaked, private, or otherwise unauthorized material is out of scope.

## Repository Documentation

- [Project context](PROJECT_CONTEXT.md) — objectives, scope, workflow, and current project state.
- [Architecture](ARCHITECTURE.md) — planned system components and data flow.
- [Decision register](DECISIONS.md) — approved decisions and unresolved choices.
- [Development log](DEVELOPMENT_LOG.md) — milestone-level progress.
- [Agent activity log](AGENT_LOG.md) — task-level work, validation, and handoffs.
- [Agent instructions](AGENTS.md) — project working agreement and development standards.

## Current Limitations

Avi-LM is not yet a trained model or a usable chatbot. No dataset, tokenizer, model checkpoint, training result, evaluation metric, or working inference/application pipeline is currently available. Performance and capability claims will be added only when supported by measured results.

## License

See [LICENSE](LICENSE) for the repository license. The license of this repository does not automatically grant reuse rights to third-party source material that may later be included in a dataset; source-specific terms must be reviewed and recorded.
