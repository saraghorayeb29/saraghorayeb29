### Hi, I'm Sara

I'm an AI engineer at GSK in London. I lead the evaluation of GSK's AI Scientist, an agent that R&D scientists use for their research, and I built the agentic judge we use to decide whether a new release is better than the last one.

Before that, at GSK:
1. Built a data auditor agent that investigates R&D datasets and writes the datasheets used in every AI accountability review;
2. Worked on the fairness and robustness of medical imaging models, and co-authored [a paper on chest X-ray counterfactuals](https://arxiv.org/abs/2609.24879) (ICLR 2027);
3. Data science with the commercial teams, and operational technology security.

I studied biomedical engineering at Imperial College London.

Here's what I've built lately:

- [deep-evaluator](https://github.com/saraghorayeb29/deep-evaluator): trace-level pairwise evaluation of agent harness changes. A blinded agentic judge compares two releases and attributes behavioural regressions to the responsible code change, with Codex or the Claude Agent SDK as the judge backend.
- [trial-desk](https://github.com/saraghorayeb29/trial-desk): natural-language querying over ClinicalTrials.gov with grounded tool use. The model emits a validated structured query plan, so every figure comes from the system of record rather than the model.
- [hermes-evals](https://github.com/saraghorayeb29/hermes-evals): evaluating self-improving agents. Controlled experiments on whether Hermes Agent's autonomous skill learning improves task performance, including on workflows the model cannot have seen in training.
- [verdict-aggregation](https://github.com/saraghorayeb29/verdict-aggregation): reliability of LLM-as-a-judge ensembles. Measures correlated errors across judge model families against human-labelled ground truth, and compares aggregation methods such as majority vote and Dawid-Skene.
