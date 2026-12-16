# Avi-LM — System Architecture

> **Status:** Initial planned architecture  
> **Last updated:** 2026-12-16  
> **Implementation status:** Not yet implemented  
>
> This document describes the intended system and its component boundaries. It is not evidence that any component has been implemented, trained, or evaluated. Values and design choices marked *open* must be decided through experiments and project-owner approval.

## 1. Architecture Overview

Avi-LM is planned as a domain-specific language-modeling system built around a decoder-only Transformer implemented in PyTorch.

The system is divided into seven stages:

1. Dataset engineering
2. Tokenization and sequence preparation
3. Transformer model development
4. Training and checkpointing
5. Evaluation
6. Inference
7. Streamlit chat application

### End-to-end development and runtime flow

```text
                  OFFLINE DEVELOPMENT / TRAINING

 Publicly documented
 aviation / aerospace sources
             |
             v
     Dataset engineering
  collect -> clean -> inspect
  deduplicate -> split -> record provenance
             |
             v
      Tokenization
  tokenizer training/selection
  encode -> pack/chunk sequences
             |
             v
   Decoder-only Transformer
       (PyTorch)
             |
             v
         Training
  next-token prediction objective
  optimization -> validation
             |
             v
    Model checkpoints + config
       (Google Drive)


                    RUNTIME / CHAT

       User prompt
            |
            v
     Streamlit chat UI
            |
            v
      Inference pipeline
  load config + checkpoint + tokenizer
  encode prompt -> autoregressive generation
            |
            v
   Avi-LM decoder-only Transformer
            |
            v
    generated token sequence
            |
            v
       decode / display
            |
            v
        Chat response
```

The chat application must use the model checkpoint produced by the Avi-LM training pipeline. Streamlit is the presentation layer, not the language model.

## 2. Component Responsibilities

### 2.1 Dataset Engineering

**Purpose:** Create a clean, traceable text corpus representative of the project's military aviation and related aerospace domain.

Expected responsibilities:

- Identify credible, lawfully accessible, publicly documented sources.
- Record source metadata and applicable usage/licensing information.
- Extract or collect text while preserving source attribution and provenance.
- Normalize text and remove clearly irrelevant material.
- Inspect encoding, formatting, OCR artifacts, boilerplate, and corrupted records.
- Detect exact and, where practical, near-duplicate content.
- Define and apply train, validation, and test splits without leakage.
- Produce dataset summaries and representative sample inspections.

**Expected output:** A versioned, documented corpus or set of split files that can be consumed by the tokenizer/training pipeline.

**Important constraints:**

- Do not treat public accessibility as proof of unrestricted reuse rights.
- Do not include classified, leaked, private, or unauthorized material.
- Keep test data isolated from training.
- Record transformations so the dataset can be reproduced and audited.

**Open decisions:** Source selection, collection method, dataset schema, cleaning policy, split ratios, target corpus size, and storage format.

### 2.2 Tokenization and Sequence Preparation

**Purpose:** Convert cleaned text into token IDs that the Transformer can process.

Expected responsibilities:

- Select or train a tokenizer appropriate for the corpus and model scale.
- Define required special tokens and their behavior.
- Encode text into token IDs and decode generated IDs back into readable text.
- Prepare fixed-length or otherwise model-compatible training sequences.
- Create next-token input/target pairs with correct alignment.
- Handle padding, truncation, sequence boundaries, and document boundaries consistently.
- Save tokenizer files and configuration alongside model artifacts.

**Expected output:** A reproducible tokenizer artifact and encoded training/validation/test data or a data-loading path that produces these sequences.

**Open decisions:** Tokenizer algorithm, vocabulary size, special-token set, context length, sequence packing strategy, and storage format.

Tokenizer and model configurations must remain compatible. A checkpoint is not independently useful if the tokenizer needed to interpret its token IDs is missing or mismatched.

### 2.3 Language Model — Decoder-only Transformer

**Purpose:** Predict the next token from the preceding token sequence and learn domain-specific language patterns from the training corpus.

The planned model is a decoder-only Transformer implemented in PyTorch. At a high level, it is expected to contain:

- Token embeddings
- Positional information (the specific method is open)
- Repeated decoder blocks
- Causal self-attention
- Feed-forward sublayers
- Residual connections and normalization
- A language-model output projection to vocabulary logits

The exact block ordering and implementation details will be specified in the model-development milestone and recorded here after approval.

#### Causal language modeling

For a token sequence:

`x_1, x_2, ..., x_T`

the model is trained to predict each next token using only the preceding context. A causal attention mask prevents a position from using information from future positions.

Training examples will therefore use appropriately shifted input and target sequences. The precise tensor shapes, masking behavior, loss calculation, and padding treatment must be tested during implementation.

**Expected output:** A PyTorch model whose configuration defines its architecture and whose forward pass produces vocabulary logits for each input position.

**Open decisions:** Parameter budget, number of layers, attention heads, embedding dimension, feed-forward dimension, context length, positional encoding, normalization, activation, dropout, and weight-tying choices.

These values must be selected with the available dataset and Colab compute limits in mind. They are not fixed by this document.

### 2.4 Training Pipeline

**Purpose:** Train the model reproducibly and produce usable checkpoints.

Expected responsibilities:

- Load the dataset and tokenizer artifacts.
- Construct batches of input token IDs and next-token targets.
- Run forward pass and calculate the language-modeling loss.
- Backpropagate gradients and update model parameters.
- Track training and validation metrics.
- Save checkpoints and enough configuration to reproduce or resume a run.
- Support a small smoke test before longer training.
- Handle interrupted Colab sessions through periodic checkpointing where practical.

The intended training objective is autoregressive next-token prediction, commonly implemented with cross-entropy loss over vocabulary logits and shifted target token IDs. Details such as ignored padding positions must be handled consistently with the chosen sequence format.

**Expected outputs:**

- Model checkpoint(s)
- Model and training configuration
- Training/validation metric history
- Run metadata, including dataset/tokenizer versions and runtime details

Large checkpoints and datasets should be stored in Google Drive rather than committed to GitHub.

**Open decisions:** Optimizer, learning-rate schedule, batch size, gradient accumulation, mixed precision, gradient clipping, training duration, checkpoint frequency, and early-stopping or model-selection policy.

### 2.5 Evaluation

**Purpose:** Determine what the model has learned, how well it predicts held-out text, and what limitations remain.

Evaluation should include both quantitative and qualitative checks.

Potential quantitative measures include:

- Validation loss
- Perplexity, when calculated and interpreted consistently
- Training/validation loss curves
- Tokenization and data-pipeline integrity checks

Qualitative evaluation should inspect generated samples across representative domain prompts, for example aircraft descriptions, aviation concepts, propulsion, aerodynamics, and historical topics. The final prompt set and scoring rubric remain open.

Evaluation should also check for:

- Memorized or near-verbatim training passages where practical
- Repetition and incoherent generation
- Unsupported or fabricated claims
- Domain coverage gaps
- Sensitivity to prompt wording
- Differences between training and held-out performance

A low validation loss does not by itself establish factual accuracy. The model is a language model trained on a finite corpus, not a guaranteed factual database.

**Expected output:** A reproducible evaluation report containing dataset/split identity, model checkpoint, metrics, sample generations, methodology, and limitations.

### 2.6 Inference Pipeline

**Purpose:** Turn a user prompt into a response using a trained Avi-LM checkpoint.

Expected responsibilities:

1. Load the model configuration and checkpoint.
2. Load the matching tokenizer.
3. Initialize the model in inference/evaluation mode.
4. Encode the prompt into token IDs.
5. Apply the model's context-length constraints.
6. Generate tokens autoregressively.
7. Apply configured decoding and stopping behavior.
8. Decode generated token IDs into text.
9. Return the response and relevant generation metadata to the caller.

Generation may expose controls such as maximum new tokens, temperature, and top-k or top-p sampling, but the final supported controls and defaults are open decisions. Greedy decoding may also be useful for deterministic tests.

The inference implementation must use the same tokenizer and compatible model configuration as training. It must not silently substitute a hosted or unrelated model.

**Expected output:** A reusable Python inference interface that can be called independently of Streamlit and tested with prompts and checkpoints.

### 2.7 Streamlit Chat Application

**Purpose:** Provide the user-facing chat interface for Avi-LM.

The approved high-level interaction is:

`User → Streamlit Chat UI → Inference Pipeline → Avi-LM Transformer → Generated Response`

Planned capabilities:

- Clean chat interface
- User input and model-generated responses
- Conversation message history within the app session
- Model loading and inference integration
- Sidebar for model information and settings
- Potential generation controls, such as temperature and maximum generated tokens
- Clear handling of missing checkpoints or loading/generation errors

The interface should be implemented after the inference pipeline works. It must display output generated by the trained Avi-LM model. Any limitations of the model should be communicated honestly; the interface must not imply that responses are verified facts.

**Expected location:** `app/main.py` and `app/components/`.

**Open decisions:** Exact layout, deployment target, session/history behavior, generation controls, and packaging.

## 3. Data and Artifact Flow

The following artifacts connect the stages:

| Stage | Main input | Main output | Intended persistence |
| --- | --- | --- | --- |
| Dataset engineering | Public source material | Cleaned corpus and split metadata | Google Drive; code and provenance docs in GitHub |
| Tokenization | Corpus and tokenizer configuration | Tokenizer files and encoded sequences/data loader | Google Drive for large artifacts; configuration/code in GitHub |
| Model development | Approved model configuration | PyTorch model implementation | GitHub |
| Training | Model, tokenized data, training configuration | Checkpoints and metric history | Google Drive for large artifacts; code/configuration in GitHub |
| Evaluation | Checkpoint and held-out data | Metrics, sample generations, report | Results/docs in GitHub; large artifacts in Drive |
| Inference | Checkpoint, model config, tokenizer, prompt | Generated response | Code in GitHub; model artifacts in Drive |
| Chat application | Inference interface and user prompt | Displayed response | App code in GitHub |

The exact file formats and directory conventions will be finalized when each component is implemented. Avoid committing large datasets, checkpoints, caches, or runtime-generated files unless explicitly agreed.

## 4. Repository Mapping

The approved repository organization maps to the architecture as follows:

| Path | Responsibility |
| --- | --- |
| `notebooks/01_dataset_engineering.ipynb` | Dataset exploration, collection/processing experiments, cleaning, and split validation |
| `notebooks/02_tokenization.ipynb` | Tokenizer experiments, training/selection, encoding, and sequence preparation |
| `notebooks/03_model_development.ipynb` | Transformer implementation experiments and model-shape/gradient checks |
| `notebooks/04_training.ipynb` | Training runs, validation, checkpointing, and experiment records |
| `notebooks/05_evaluation.ipynb` | Quantitative and qualitative evaluation |
| `src/avi_lm/data/` | Reusable dataset and preprocessing code |
| `src/avi_lm/tokenizer/` | Tokenizer loading, encoding, decoding, and sequence utilities |
| `src/avi_lm/model/` | Model definition and model configuration support |
| `src/avi_lm/training/` | Training loop, loss, optimization, and checkpoint utilities |
| `src/avi_lm/evaluation/` | Evaluation metrics and generation/evaluation helpers |
| `app/` | Streamlit chat interface |
| `configs/` | Versioned model, data, training, and inference configurations as needed |
| `tests/` | Focused tests for reusable components |
| `scripts/` | Repeatable command-line tasks where useful |
| `AGENTS.md` | Agent working rules |
| `PROJECT_CONTEXT.md` | Project background and objectives |
| `DECISIONS.md` | Approved technical decisions |
| `DEVELOPMENT_LOG.md` | Milestone progress |
| `AGENT_LOG.md` | Chronological agent activity and handoffs |
| `README.md` | Public-facing project documentation |

Notebooks are the agreed Colab experimentation workflow; reusable code should progressively be kept in `src/avi_lm/` rather than leaving the complete implementation trapped in notebooks.

## 5. Configuration and Reproducibility

The architecture, data pipeline, training run, and inference path must be connected through explicit configuration and saved artifacts.

At minimum, each meaningful training run should be traceable to:

- Model configuration
- Tokenizer identity and files/version
- Dataset identity and split version
- Training configuration
- Random seed, where practical
- Runtime/hardware information
- Checkpoint identifier and storage location

The model checkpoint, tokenizer, and model configuration must be treated as a compatible bundle. Record enough information to load the exact trained model later.

Avoid embedding secrets or machine-specific paths in configuration files. Use Colab secrets or environment variables for credentials if they become necessary.

## 6. Compute and Resource Considerations

The agreed execution environment is Google Colab. Available accelerator type and quota may vary by session.

The project owner also has a local laptop with an NVIDIA RTX 3050 4GB VRAM, but Colab is the preferred environment for model training. Architecture choices must be realistic for the actual available compute, memory, dataset size, and project timeline.

Before committing to a full training run:

- Verify that the model can complete a forward and backward pass.
- Measure memory use on a representative batch.
- Run a short training smoke test.
- Confirm that checkpoint saving and loading work.
- Estimate training time from observed throughput rather than unsupported assumptions.

No fixed parameter count, training duration, or hardware guarantee is established here.

## 7. Testing Boundaries

Each component should be testable independently.

| Component | Essential validation |
| --- | --- |
| Dataset engineering | Schema, sample inspection, provenance, split integrity, duplicate/leakage checks |
| Tokenizer | Encode/decode behavior, special tokens, vocabulary bounds, representative text |
| Model | Tensor dimensions, causal behavior, loss calculation, gradient flow |
| Training | Smoke run, loss/metric logging, checkpoint save and reload |
| Evaluation | Correct held-out split, reproducible metrics, inspectable generated samples |
| Inference | Prompt encoding, context handling, generation termination, decoding |
| Streamlit app | Correct checkpoint/tokenizer loading and real model-generated responses |

A coherent group of related tasks should be validated at milestone checkpoints. Do not claim a component is complete merely because its code has been written.

## 8. Security, Data Use, and Reliability

- Use only public, lawfully accessible sources whose usage terms have been reviewed.
- Do not include classified, leaked, private, or unauthorized information.
- Keep credentials and personal information out of source code and repository history.
- Treat collected documents as untrusted input; inspect malformed or adversarial content during preprocessing.
- Preserve source provenance and disclose limitations in dataset coverage.
- Present model responses as generated text, not verified operational guidance.
- Do not imply the model is suitable for real-world military, aviation safety, maintenance, or operational decisions.

## 9. Planned Implementation Sequence

The current intended sequence is:

1. **Project foundation:** finish the core documentation and establish the working repository structure.
2. **Dataset engineering:** identify appropriate sources, define the corpus format, collect/process an initial dataset, and inspect its quality.
3. **Tokenization:** select/train a tokenizer, validate it, and prepare sequences.
4. **Model development:** implement the decoder-only Transformer and verify forward pass, loss, masking, and gradients.
5. **Training:** run smoke tests, train, save checkpoints, and track metrics.
6. **Evaluation:** measure held-out performance and inspect generated outputs and limitations.
7. **Inference:** build and test a reusable checkpoint-backed generation pipeline.
8. **Chat application:** connect Streamlit to the inference pipeline and validate end-to-end behavior.
9. **Release preparation:** update README, setup instructions, results, limitations, and reproducibility details.

This sequence is a plan. Actual progress and any approved changes must be recorded in the development and agent logs.

## 10. Open Architecture Questions

The following questions remain unresolved and should be addressed at the relevant milestone rather than guessed now:

- Which public sources provide a useful and legally reusable initial corpus?
- What corpus size and domain balance are feasible within the project timeline?
- Which tokenizer best fits the text and intended model scale?
- What model size and context length fit the available Colab resources?
- Which positional representation and decoder-block details should be used?
- What training configuration gives a useful baseline under compute constraints?
- Which held-out evaluation set and qualitative rubric best measure domain-language performance?
- Where and how will the Streamlit app be run or deployed?

Changes to core architecture require project-owner approval and must be reflected in `DECISIONS.md`.

## 11. Change History

- **2026-12-16:** Initial planned architecture documented. No model, dataset, training run, evaluation, inference pipeline, or chat application is claimed as implemented.
