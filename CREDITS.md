# Credits

Doodle is trained on the work of many people. We credit every source below, whether or not its licence requires it.
Only data whose licence allows commercial use is used (public domain, CC0, CC-BY, MIT, Apache-2.0, BSD, ISC, ODC-By and similar).
CC-BY-SA, non-commercial and unclear-licence data is excluded. Licence details and the checks we made: `DATASET_LICENSES.md`.
Not legal advice. Last updated 2026-12-13.

## General text, maths and science
| Source | Authors / publisher | Licence |
|---|---|---|
| FineWeb-Edu | Hugging Face (FineWeb team); text from Common Crawl | ODC-By 1.0 |
| FineMath | Hugging Face | ODC-By 1.0 |
| Cosmopedia v2 | Hugging Face | Apache-2.0 |
| Common Pile v0.1 (public-domain and openly licensed text: peS2o, arXiv papers, PubMed, DOAB, LibreTexts, Pressbooks, OER Commons, Project Gutenberg, pre-1929 books, Library of Congress, USGPO, regulations, UK Hansard, YouTube transcripts, Ubuntu IRC, PEPs) | Kandpal et al., "The Common Pile v0.1: An 8TB Dataset of Public Domain and Openly Licensed Text" (2025), EleutherAI / University of Toronto / Vector Institute / Hugging Face and others. Per-record licences are public domain, CC0 or CC-BY (strict mode). | Per record |

## Code
| Source | Authors / publisher | Licence |
|---|---|---|
| The Stack v2, via Common Pile "Stack V2 Edu" and GitHub Archive subsets | BigCode (Hugging Face and ServiceNow); Lozhkov et al., "StarCoder 2 and The Stack v2" (2024); filtered by Common Pile. Each file keeps the licence of its repository (Blue Oak Council list: MIT, Apache-2.0, BSD, ISC, CC0, Unlicense and similar). The authors of those repositories wrote the code. | Per file, permissive only |
| starcoderdata (permissive files) | BigCode | Per file, permissive only |
| OpenCodeInstruct | NVIDIA | CC-BY-4.0 |
| self-oss-instruct-sc2 | BigCode | ODC-By |
| CommitPackFT | Muennighoff et al., "OctoPack" (BigCode). Commits come from repositories with MIT, Apache-2.0, BSD, ISC, CC0 or Unlicense licences; other licences are removed. | MIT dataset licence, per-repo permissive |
| code_contests | Google DeepMind, "Competition-level code generation with AlphaCode" (Li et al., 2022). Problems and human solutions come from Codeforces and other contest sites. | CC-BY-4.0 |

## Tool use and phone control
| Source | Authors / publisher | Licence |
|---|---|---|
| ToolACE | Team-ACE | Apache-2.0 |
| glaive-function-calling-v2 | Glaive AI | Apache-2.0 |
| hermes-function-calling-v1 | NousResearch | Apache-2.0 |
| AndroidControl (parsed) | Google Research, Li et al., "On the Effects of Data Scale on UI Control Agents" | Apache-2.0 (derived set MIT) |

## Language
| Source | Authors / publisher | Licence |
|---|---|---|
| Tatoeba sentence pairs (English-Hindi) | Tatoeba contributors, tatoeba.org | CC-BY-2.0 FR |

## Data we generate ourselves
Agent trajectories (write, run, test, fix, install, plan, memory, git) are produced by our own programs and by really executing code and commands (Python, Alpine Linux via proot, git, apk, pip) in a sandbox. No other model writes any of this data. Task ideas for these programs are our own.

## Removed or excluded (kept here for the record)
Vezora/Tested-143k-Python-Alpaca (unclear provenance, removed), Evol-Instruct-Code (CC-BY-NC-SA), Mind2Web and GUI-Odyssey (research-only wording), AitW, AMEX, AndroidLab (licence unconfirmed), Databricks Dolly-15k (CC-BY-SA, not used).

## Added in the 2026-12-13 mix
| Source | Authors / publisher | Licence | Used for |
|---|---|---|---|
| tldr pages (android, linux, windows, osx, freebsd, common and other platforms) | The tldr-pages team and contributors, https://github.com/tldr-pages/tldr | CC-BY-4.0 | Command questions and answers for each operating system |
| Windows commands reference | Microsoft, MicrosoftDocs/windowsserverdocs | CC-BY-4.0 (code samples MIT) | Windows command syntax, parameters, examples |
| PowerShell cmdlet reference | Microsoft, MicrosoftDocs/PowerShell-Docs | CC-BY-4.0 (code samples MIT) | PowerShell cmdlets and examples |
| Debian archive Contents index; Alpine Linux APKINDEX; Termux package list | The Debian, Alpine Linux and Termux projects | Package names and file paths (facts) | Which package provides a command, how to install it |
| code_contests (problems, tests, correct and incorrect human solutions in Python, C++, Java) | Google DeepMind (AlphaCode); problems from Codeforces and other contest sites, with their authors and submitters | CC-BY-4.0 | Verified solve rows, real debug-and-fix rows and tool-loop rows. Every output is produced by running the programs. |
| CommitPackFT (real commits) | Muennighoff et al., OctoPack, BigCode; commits by the authors of the permissively licensed repositories | MIT dataset licence; repositories MIT, Apache-2.0, BSD, ISC, CC0, Unlicense | "Modify this file" rows |
| Stack v2 Edu (Common Pile), language-balanced slice incl. Java, C++, C, C#, Go, Python, JS, TS, Shell, Rust, PHP, Swift, Ruby | BigCode / Common Pile; the repository authors | Per file, permissive (Blue Oak Council list) | Code pretraining (`ocode2`) |
| Real multi-file projects rebuilt from Stack v2 Edu (README + code files of one repository) | The repository authors. The exact repositories and licences are listed in `credits_projects.jsonl` next to the data. | Per repository, permissive | Project-structure trajectories (`dproj`) |
| Android shell command outputs and Alpine, git, apk, pip captures | Produced by running real commands on our own test devices | Ours | Operating-system awareness rows |

Per-record attribution data (repository names and licences) is stored with each data build (`credits_projects.jsonl`, `lic` fields).

## Added 2026-12-13 (task and web-action dialogues, builder `bitllm-open-tasks`)
- **MultiWOZ 2.2**: Budzianowski et al., University of Cambridge and collaborators. Human-written booking dialogues (restaurant, hotel, train, taxi, attraction). License: MIT.
- **Taskmaster-1 and Taskmaster-2**: Byrne et al., Google Research. Human-written task dialogues (flights, food ordering, hotels, movies, music, restaurants, sports). License: CC-BY-4.0.
- **Mind2Web**: Deng et al., OSU NLP Group. Human-recorded web-task action sequences on real websites (train split only). License: CC-BY-4.0.
- Not used for now: AndroidControl and Android in the Wild (Google) because no explicit data license was confirmed; Schema-Guided Dialogue (CC-BY-SA); WebLINX (non-commercial).

