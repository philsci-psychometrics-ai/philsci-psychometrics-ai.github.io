# Philosophy of Science and Psychometrics for Empirical AI Research and Applications

An open textbook by Elliot Tower: **https://philsci-psychometrics-ai.github.io**

This textbook examines how to draw conclusions from evidence in AI research, and how to act on them. It teaches the core ideas from two fields, the philosophy of science and psychometrics, and applies them to AI evaluation, AI safety and interpretability. The 24 chapters are grouped in five parts: Evidence, Explanation, Objects of Study, Mechanism and Transfer. A PDF is available on [Zenodo](https://zenodo.org/records/25825732).

## Claude Code plugin

This repository is also a plugin for [Claude Code](https://code.claude.com/docs), for applying the textbook's ideas to your own experiments, evaluations and papers. To install it, run:

```
/plugin marketplace add philsci-psychometrics-ai/philsci-psychometrics-ai.github.io
/plugin install philsci-psychometrics-ai@philsci-psychometrics-ai
```

Then ask a question about a result, such as "Does this ablation show that the model uses the part?" The plugin needs no other setup. See the [plugin page](https://philsci-psychometrics-ai.github.io/claude-code-plugin/) for an example.

## Repository

| Folder | Contents |
|---|---|
| `src/content/docs/` | The chapters, in Markdown |
| `claims/` | Records of the quotations and their sources, checked with [`citations`](https://reproducible.science/tools/citations/) |
| `skills/` | The Claude Code skill |

To preview the site, run `npm ci` and `npm run dev`.

## Citation

Tower, E. (2026). *Philosophy of Science and Psychometrics for Empirical AI Research and Applications*. Zenodo. https://zenodo.org/records/25825732

```bibtex
@book{tower2026philscipsych,
  author    = {Tower, Elliot},
  title     = {Philosophy of Science and Psychometrics for Empirical AI Research and Applications},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25825732},
  url       = {https://philsci-psychometrics-ai.github.io}
}
```

## License

The text is licensed under [CC BY-NC-ND 4.0](LICENSE) and the code under the [MIT License](LICENSE-CODE). Quoted passages remain under their authors' copyright.
