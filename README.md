# Doodle

**Doodle** is a small language model built from scratch, designed to run **on a phone**.
It is a personal project by Priyanshu Kumar, trained on openly licensed, human-written data only.

> Status: **training in progress**. See [PROGRESS.md](PROGRESS.md) for the current step and results.

## Goal
Build one good, general-purpose **base model** that does everyday tasks reasonably well (writing, simple code, maths, translation, tool use), without being a specialist in any one thing.
Later it can be fine-tuned or trained further for specific jobs. A separate reasoning model and a "mini coding assistant on the phone" are planned as follow-up projects.

## The main ideas
- **Ternary weights ("1-bit"-style).** Weights are limited to three values (-1, 0, +1) and trained with quantisation-aware training, so the model is small in memory and fast on a phone CPU.
- **Hybrid design.** Most layers use a linear-time "delta" recurrent mechanism, with a few full-attention layers mixed in. This keeps long inputs cheap on a phone while keeping good recall.
- **Size.** About 540 million parameters.
- **Phone-first.** A custom on-device runtime runs the model locally, with no network.
- **Open data only.** Public-domain, CC0, CC-BY and permissively licensed sources; every source is credited in [CREDITS.md](CREDITS.md). No outputs from other AI models are used for training.
- **Verified data.** Code and tool-use examples are produced by really running the code, so the answers are checked, not guessed.

## How it is being optimised (high level)
Training speed matters because compute is limited, so we keep profiling and tuning the training loop (compiler fusion, memory use, chunking of the recurrent layers). Speed has gone from about 11k to about 26k tokens per second on two GPUs. We also re-check the model at every checkpoint on our own test set (four sampling styles from strict to creative, plus multi-turn and tool-use chains) and fix the weak spots in the data.

## Where it is today
It writes fluent text, but it still makes many mistakes: arithmetic, facts, writing correct code, and deciding when to call a tool. This is expected at this point of training (the learning rate has not decayed yet and the chat/instruction stage has not started). Details and numbers are in [PROGRESS.md](PROGRESS.md).

## What to expect at the end
- A fluent, more consistent general model after the learning-rate decay and the chat/instruction stage.
- More reliable answer format, tool use and code-versus-explanation behaviour.
- Honest limits: with a small token budget, broad knowledge will still trail much larger models.

## Roadmap
1. Finish the base training run (about 40B tokens), evaluate, publish checkpoints.
2. Continue training with new data (code in many languages, maths, AI/ML text) in a new phase.
3. Reasoning variant built on the base model.
4. A small coding assistant running fully on the phone.

## Model files
Checkpoints are published as GitHub Releases (see the Releases page). They are work-in-progress snapshots, not finished models.

## Author
Priyanshu Kumar. This is the only author of the project.

## Licence
Documentation: CC-BY-4.0. Model weights are released as research snapshots; see each release for terms.
