---
title: Philosophy of Science for Machine Learning Research
description: An open textbook on philosophy of science for machine learning research.
head:
  - tag: title
    content: Philosophy of Science for Machine Learning Research
---

Machine learning research is an empirical science: it runs experiments and draws conclusions from them. This textbook applies the philosophy of science to that work.

### How do we learn about the world from data and experiments?

Between data and a scientific conclusion sit five questions, each worked out by different fields:

- **Evidence** *(philosophy of science, statistics, psychometrics)*: could the test have failed, and does the score measure what it is named for?
- **Explanation** *(philosophy of science)*: why does the outcome occur, beyond predicting it?
- **Objects of Study** *(philosophy of science and language, medicine)*: what is being studied, and when do two studies study the same thing?
- **Mechanism** *(philosophy of science, causal inference)*: what parts and activities produce it?
- **Transfer** *(causal inference)*: when does a finding in one system or setting hold in another?

No single textbook covers all five questions; answering them requires methods spread across many fields. Current research in machine learning often spans several of them. Testing applies to every experiment. AI evaluations commonly address **evidence**: measurement and validity, whereas mechanistic interpretability commonly addresses **mechanism** and **explanation**. **Transfer** is less often tested.

AI systems are now used throughout the scientific research process, from proposing hypotheses to interpreting results. This makes research methodology increasingly important.

This site's chapters quote the Stanford Encyclopedia of Philosophy extensively, applying its concepts to machine learning research. Each chapter works through its ideas with examples from the fields they fit: science, machine learning, agent evaluation, LLM evaluation, mechanistic interpretability and AI safety. Together, the chapters unify the fields above into a common vocabulary for empirical research methodology.

**Reading paths**

The chapters below can be read in any order. For a particular topic, start here:

- **Benchmarks and leaderboards:** [Measurement](/measurement/measurement/) → [Validity](/measurement/validity/) → [Optimization and Its Targets](/optimization/optimization-and-its-targets/)
- **Experiments run and reported by an agent:** [Falsification and Severe Testing](/testing/falsification-and-severe-testing/) → [Forking Paths](/forking/forking-paths/) → [Stopping and Evidence](/stopping/stopping-and-evidence/)
- **How a model works:** [Individuation](/mechanism/individuation/) → [Mechanism](/mechanism/mechanism/) → [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/) → [Intervention and Use](/mechanism/intervention-and-use/)
- **Why a system did what it did in one case:** [Causation and Intervention](/causation/causation-and-intervention/) → [Actual Causation](/causation/actual-causation/) → [Intervention and Use](/mechanism/intervention-and-use/)
- **Whether two studies found the same thing:** [Fuzzy Categories and Splitting](/categories/fuzzy-categories-and-splitting/) → [Names and Descriptions](/names/names-and-descriptions/) → [Identity Criteria](/identity/identity-criteria/)
- **A result carried to a new model or dataset:** [Identity Across Systems](/identity/identity-across-systems/) → [Transfer and Scope](/transfer/transfer-and-scope/) → [Scope and Licensing](/scope/scope-and-licensing/)

**Part 1: Evidence**

| # | Page | The question it asks |
|---|---|---|
| 1 | [Falsification and Severe Testing](/testing/falsification-and-severe-testing/) | When does a result that agrees with a hypothesis count as evidence for it? |
| 2 | [Forking Paths](/forking/forking-paths/) | How many analyses stand behind the one reported? |
| 3 | [Stopping and Evidence](/stopping/stopping-and-evidence/) | Does the evidence depend on when an experiment stops? |
| 4 | [Measurement](/measurement/measurement/) | When does a score measure the thing it is named for? |
| 5 | [Validity](/measurement/validity/) | What does a score license you to infer and do? |
| 6 | [Optimization and Its Targets](/optimization/optimization-and-its-targets/) | When does optimizing a score bring you closer to what the score stands for? |

**Part 2: Explanation**

| # | Page | The question it asks |
|---|---|---|
| 7 | [Prediction and Explanation](/explanation/prediction-and-explanation/) | When does a model that predicts well also explain what it predicts? |
| 8 | [Causation and Intervention](/causation/causation-and-intervention/) | When does a difference in the data show that one thing causes another? |
| 9 | [Actual Causation](/causation/actual-causation/) | Which of several possible causes brought about this outcome? |
| 10 | [Data and Phenomena](/data/data-and-phenomena/) | When does a fit to the data tell you something about the world? |
| 11 | [Simulation and Understanding](/simulation/simulation-and-understanding/) | Can a model nobody can follow still give understanding? |
| 12 | [Values and Evidence](/values/values-and-evidence/) | Who decides when the evidence is enough? |

**Part 3: Objects of Study**

| # | Page | The question it asks |
|---|---|---|
| 13 | [Fuzzy Categories and Splitting](/categories/fuzzy-categories-and-splitting/) | Should we study a fuzzy category as a whole, or split it? |
| 14 | [Names and Descriptions](/names/names-and-descriptions/) | When do two results that share a name support each other? |
| 15 | [Identity Criteria](/identity/identity-criteria/) | What changes when the rule for counting two cases as the same changes? |
| 16 | [Individuation](/mechanism/individuation/) | How do you choose the parts to study? |

**Part 4: Mechanism**

| # | Page | The question it asks |
|---|---|---|
| 17 | [Mechanism](/mechanism/mechanism/) | When does a model say how something works, rather than only that it happens? |
| 18 | [Models of Mechanisms](/mechanism/models-of-mechanisms/) | When does a model of a mechanism describe how it actually works? |
| 19 | [Parts of a Mechanism](/mechanism/parts-of-a-mechanism/) | How do you tell whether a part belongs to the mechanism? |
| 20 | [Intervention and Use](/mechanism/intervention-and-use/) | Does a knockout show that the system uses the part? |

**Part 5: Transfer**

| # | Page | The question it asks |
|---|---|---|
| 21 | [Identity Across Systems](/identity/identity-across-systems/) | What evidence shows that a name used in a new system picks out the same thing? |
| 22 | [Transfer and Scope](/transfer/transfer-and-scope/) | When does a result found in one setting hold in another? |
| 23 | [Scope and Licensing](/scope/scope-and-licensing/) | What is a result's scope, and what decisions does it license? |

**Foundations**

Beyond the philosophy of science, the chapters rely on two additional foundations: psychometrics and causal inference. Each page maps its field and the textbooks available.

| Page | What it maps |
|---|---|
| [Psychometrics](/fields/psychometrics/) | Reliability, item response theory, factor analysis and validity, and which textbook teaches it |
| [Causal Inference](/fields/causal-inference/) | The kinds of causal question, what each assumes, and which textbook teaches it |

**Limitations**

The chapters cover the standard positions in each debate, but do not constitute a complete survey of the literature.

**Sources and quotations**

Quotations are verified against their source text using the [`citations`](https://reproducible.science/tools/citations/) CLI tool, visible in the repository's [claims folder](https://github.com/ai4science-philsci/ai4science-philsci.github.io/tree/main/claims).

**Use of AI tools**

Claude Code (Anthropic) was used for assembling sources, extracting quotations and drafting text. Perplexity (Perplexity AI) was used for literature search and review of drafts. The author wrote, edited and revised the text and takes full responsibility for the work.

**Citation**

Tower, E. (2026). *AI for Science × Philosophy of Science*. Zenodo. https://zenodo.org/records/24118272

```bibtex
@book{tower2026ai4sciphilsci,
  author    = {Tower, Elliot},
  title     = {{AI} for Science $\times$ Philosophy of Science},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24118272},
  url       = {https://ai4science-philsci.github.io}
}
```

**License**

The text is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), and the site's code under the [MIT License](https://github.com/ai4science-philsci/ai4science-philsci.github.io/blob/main/LICENSE-CODE). Quoted passages remain under their authors' copyright.

**Contact:** [elliot@elliottower.ai](mailto:elliot@elliottower.ai)
