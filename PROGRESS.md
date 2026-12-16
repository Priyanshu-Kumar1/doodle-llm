# Progress log

Updated as training moves forward.

## Current status (2026-12-16)
| Item | Value |
|---|---|
| Model | Doodle, ~540M parameters, ternary weights, hybrid delta/attention |
| Training step | ~36,900 of 152,587 (about 24%) |
| Tokens seen | ~9.7B of a 40B-token budget |
| Speed | ~26k tokens/s (2 GPUs) |
| Training loss | about 2.0-2.2 (still falling slowly) |
| Estimated finish | around 30 December 2026 |

## Checkpoint evaluation (own test set, 139 prompts)
A prompt counts as passed if at least 60% of repeated runs are correct. All four sampling styles are reported.

| Step | Prompts passed | Strict | Precise | Balanced | Creative |
|---|---|---|---|---|---|
| 24,000 | 56 / 139 | 86 | 88 | 88 | 82 |
| 24,760 | 56 / 139 | 80 | 85 | 88 | 71 |
| 36,000 | 62 / 139 | 73 | 81 | 88 | 80 |

(Per-style columns are the number of prompts answered correctly by majority vote in that style.)

## Honest notes
- The model still fails many basic tasks: arithmetic, facts, writing correct code, and choosing between answering and calling a tool.
- This is a mid-training snapshot at peak learning rate, before the final decay and the chat/instruction stage. Scores are expected to improve mainly in the last third of training.
- Results move up and down between checkpoints; we do not cherry-pick.

## Milestones
- Base architecture and on-device runtime working on a phone.
- Data pipeline with licence checks and verified code/tool data.
- Training run resumed and sped up (about 2.4x faster than the slowest period).
- Next: finish the base run, then the chat stage, then evaluate against Gemma, Qwen, LFM and MiniCPM models of similar size.
