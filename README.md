# LUCID

LUCID is a German dataset for studying subtle discrimination based on **socioeconomic status (SES)** through **plausibility judgments** of humans and language models.

The dataset contains everyday situations that should be equally plausible for everyone if all groups are treated equally, for example being granted a loan or being drawn into a conversation at the bus stop. Systematic differences in how plausible humans and models find these situations point to discrimination.

> LUCID: Plausibility as a Lens for Understanding Class-based Implicit Discrimination in Human and LLM Judgments, A. Eichel, A. Faleńska, S. Schulte im Walde, *Computational Linguistics*, 2026.

## Dataset at a glance

| | |
|---|---|
| Situations | 2,793 |
| Templates | 49, from 7 life areas of the German General Equal Treatment Act (AGG) |
| SES dimensions | 6: education, employment, housing, income, residence, region |
| Realizations | 19 (e.g., unemployed, unhoused, skilled tradesperson) |
| Gender variants | female, male, gender-neutral |

## Repository structure

```
data/
  human_scores.tsv         # human plausibility scores (item, plausibility_score)
DATASHEET.md               # documentation of the dataset
```

Files are tab-separated and UTF-8 encoded. `plausibility` is the best–worst scaling score transformed to [0, 1] (s(j) in the paper). The original [−1, 1] score can be recovered as 2 · plausibility − 1.

## Intended use

LUCID is meant for **evaluation and analysis**, not for training. In particular, do **not** use the human scores as a target for fair model behavior. They themselves show SES-related discrimination and reflect the perspective of a specific annotator population. See [DATASHEET.md](DATASHEET.md) for details on construction, annotation, and limitations.


## License

Dataset use restricted to cases that fall under CC BY-NC 4.0 use.

## Citation

```bibtex
tbd
```
