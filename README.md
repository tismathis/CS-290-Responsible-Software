# CS-290 Responsible Software: Exercise Notebooks

Exercise notebooks from **CS-290 Responsible Software**, a course about the ethical side of building software and data systems: safety, fairness, and the trade-offs behind algorithmic decisions. I took this course and completed these exercises.

> **Authorship.** These notebooks are the **official answer notebooks written by the course teaching team**, not my own code. The authors are credited at the top of each notebook (Athina Papageorgiou Koufidou, Yingxuan You, Maxime Lelièvre, Eugène Bergeron, Cécile Hardebolle and the Responsible software team). They are shared here under their [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) license as a reference for the topics I studied. Where the notebooks adapt third-party material, the original sources are cited inside them.

## Notebooks

| # | Notebook | Topic | Tools and methods |
|---|----------|-------|-------------------|
| 00 | [Introduction: ethical dilemmas](notebooks/00_introduction_ethical_dilemmas.ipynb) | Python basics through the "Moral Machine" self-driving-car dilemmas and analysis of survey responses | Python, pandas, matplotlib |
| 01 | [Safety: content moderation](notebooks/01_safety_content_moderation.ipynb) | Detecting harmful posts: keyword filters, opinion lexicons, sentiment analysis, transformer classifiers, and how each one fails | NLTK (VADER), Hugging Face `transformers`, scikit-learn metrics |
| 02 | [Safety: content recommendation](notebooks/02_safety_content_recommendation.ipynb) | Simulating users of a recommender system: random, sponsored and preference-based recommendations and their effect on what users see | pandas, simulation |
| 03 | [Fairness: university admissions](notebooks/03_fairness_university_admissions.ipynb) | Designing an admissions score, finding where bias comes from, tuning weights for fairness, and the UC Berkeley admissions data (Simpson's paradox) | pandas, NumPy, seaborn, SciPy optimization |
| 04 | [Fairness: recidivism prediction](notebooks/04_fairness_recidivism_prediction.ipynb) | The COMPAS debate (ProPublica vs. Northpointe), conflicting fairness metrics, a logistic regression model, and bias mitigation | scikit-learn, AIF360, pandas, matplotlib |

## Concepts covered

- Data cleaning, normalization and exploratory analysis with pandas
- Visualization of distributions and group outcomes (boxplots, histograms, count plots)
- Text classification for moderation: lexicons, sentiment scores, pretrained transformers, F1 score
- Recommender-system simulation and feedback effects
- Fairness metrics: demographic parity, error-rate balance, predictive parity, and why they can't all hold at once
- Logistic regression and fairness-aware pre- and in-processing (AIF360)

## Running the notebooks

The outputs are saved, so the notebooks can be read directly on GitHub. They import course helper modules (`res/`, `src/`) and datasets that are **not included** in this repository, so they won't run as-is.

Main libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, `nltk`, `transformers`, `torch`, `aif360`.

## License

The notebook content is © the CS-290 Responsible software team and is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) except where otherwise noted in each notebook. The only changes made here are the file names.
