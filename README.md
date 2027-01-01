AI engineer in London focused on agent systems and empirical evaluation.

I build production AI agents and evaluation infrastructure that measures how agent behaviour changes across releases, where automated judges share blind spots, and when self-improving loops actually help. Earlier work spanned applied ML, model robustness and fairness, and security. I co-authored [Generating Chest X-Ray Counterfactuals by Specialising Foundation Image Models](https://arxiv.org/abs/2609.24879) (ICLR 2027) and hold an MEng from Imperial College London.

### Start here

- [deep-evaluator](https://github.com/saraghorayeb29/deep-evaluator): flagship repository. Blinded trace-level evaluation for coding agent harnesses (Codex, Claude Code, Hermes Agent, and Inspect AI `.eval` logs) that inspects full execution traces and Git diffs to isolate the code change behind a regression, and tests whether single-run judge verdicts hold up under same-version controls.
- [hermes-evals](https://github.com/saraghorayeb29/hermes-evals): controlled learning-versus-testing experiments on self-improving agents, separating explicit error-feedback retention from unsupervised self-review.
- [trial-desk](https://github.com/saraghorayeb29/trial-desk) ([live demo](https://saraghorayeb.dev/trial-desk/)): multi-turn clinical-trial search agent over live ClinicalTrials.gov data, with code-validated tool calls and citation gating against uncited claims.
- [verdict-aggregation](https://github.com/saraghorayeb29/verdict-aggregation): measures correlated errors across LLM-as-a-judge model families against human labels and selects cost-optimal panels using Dawid-Skene and majority-vote baselines.

Explore the repositories above, try the [Trial Desk demo](https://saraghorayeb.dev/trial-desk/), or connect on [LinkedIn](https://www.linkedin.com/in/sara-ghorayeb-30882b197/).

<!-- Owner: Sara Ghorayeb. Last reviewed: 2027-01-01. Review triggers: merged upstream PR, new repository release, paper update, role change. -->
