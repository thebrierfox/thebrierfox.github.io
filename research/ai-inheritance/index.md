---
layout: default
title: Deliberate AI inheritance | William Kyle Million
---

# Deliberate AI inheritance

**[William Kyle Million](https://orcid.org/0009-0009-0599-3076) · IntuiTek¹ · Research notes 01 and 02 · December 2026**

Can a successor model use what two specialists learned? These two studies ask how to tell which priorities survived, where the combined model fails and whether another learner can repeat its decisions.

## 01 · What a Model Merge Leaves Undecided

*A disagreement test for deliberate AI inheritance*  
December 25, 2026 · Version 1.0

A linear merge agreed with a rule that penalized joint risk on 84.89% of 320,000 synthetic decisions. On the 46,912 choices where the penalty changed the preferred answer, agreement fell to 5.73%. Combining scores gave exactly the same choices as merging parameters. The penalty sweep and disagreement analysis were retrospective.

[Read the study](01/) · [Paper (PDF)](01/What-a-Model-Merge-Leaves-Undecided.pdf) · [Reproduction package](01/Model-Merge-Reproduction-v1.zip) · [BibTeX](01/citation.bib) · [Checksums](01/SHA256SUMS.txt)

## 02 · What survives a change of method?

*Combining two learned priorities, testing a disputed choice and tracing both into a second learner*  
December 26, 2026 UTC · Version 1.0

A combined model matched a system that consulted the specialists separately on all 32,256 primary evaluations. A student model attempted 384 prohibited actions after permission was revoked and caused 48 simulated duplicates. These controlled tasks show where behavior changed during transfer. They do not establish reliable adaptation across methods.

[Read the study](02/) · [Paper (PDF)](02/What-Survives-a-Change-of-Method.pdf) · [Code and data](02/Method-Code-and-Data.zip) · [Model weights](https://research.intuitek.ai/study/Method-Checkpoints.zip) · [BibTeX](02/citation.bib) · [Checksums](02/SHA256SUMS.txt)

## Verify and reproduce

For Note 01, extract the reproduction package and follow its README. For Note 02, extract both archives into the same directory and follow the [reproduction instructions](https://github.com/thebrierfox/thebrierfox.github.io/blob/main/research/ai-inheritance/02/README.md). The article links above include the full experiment downloads.

This repository also stores a complete copy of the weights in three parts. On Linux, from the `02` directory, reassemble and check the files with

```sh
cat weights/Method-Checkpoints.zip.part1 weights/Method-Checkpoints.zip.part2 weights/Method-Checkpoints.zip.part3 > Method-Checkpoints.zip
sha256sum -c SHA256SUMS.txt
```

## Provenance and permissions

William Kyle Million originated the research question and directed both studies. Aegis (OpenAI ChatGPT) designed and ran the first study, wrote the software, checked the results and drafted its text. Aegis and Codex designed, ran, checked and wrote the second study. Both use synthetic data. Neither has received external peer review.

The December 26 distribution updates the web addresses and checksums. The research code, model weights, numerical results and conclusions are unchanged.

Permission is granted to download, inspect and run these releases and to modify them privately to reproduce the results. Other rights, where applicable, are reserved. This notice preserves uses already permitted by law.
