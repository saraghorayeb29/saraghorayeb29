# Sara Ghorayeb

I'm an AI engineer in London. I lead the evaluation of a production biomedical research agent, which mostly means deciding when an agent's output can be trusted: agent judges, calibration against human labels, and checks that run on every release. Before that I studied biomedical engineering at Imperial College London.

The repositories below are the public part of that work, built on public data. Each one starts from a question, and its README says what was run, what the numbers are and where they stop.

## Projects

- [deep-evaluator](https://github.com/saraghorayeb29/deep-evaluator): when a coding agent's harness changes, did the agent get better or worse, and which change caused it? A blinded agent judge, run with Codex or the Claude Agent SDK, tested on 85 before/after pairs of the Codex CLI.
- [trial-desk](https://github.com/saraghorayeb29/trial-desk): can people ask a medical registry questions in plain English without the model inventing numbers? The model only writes a validated query, so every number comes from ClinicalTrials.gov.
- [hermes-evals](https://github.com/saraghorayeb29/hermes-evals): do AI agents that write notes to themselves after each task actually get better at the job? A 670-session test of Hermes Agent's skill learning.
- [verdict-aggregation](https://github.com/saraghorayeb29/verdict-aggregation): if you ask several AI judges, are you getting several opinions or the same one repeated? Measured on 13 judges and human expert labels.

## Paper

- *Generating Chest X-Ray Counterfactuals by Specialising Foundation Image Models*, co-author. [arXiv:2609.24879](https://arxiv.org/abs/2609.24879)

London. English, French, Arabic.
