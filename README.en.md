<p align="center">
  <img src="assets/banner.svg" alt="Lucas Mazzetti — Economics, data and scientific computing" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/LucasMazzetti">🇧🇷 Português</a> &nbsp; | &nbsp; <strong>🇺🇸 English</strong>
</p>

<h1 align="center">Lucas Sanábio Mazzetti Ferreira</h1>
<p align="center">
  <strong>Economics · UFJF | Econometrics · Quantitative Economics · Data Science</strong>
</p>
<p align="center">
  <a href="#about-me">About me</a> ·
  <a href="#featured-research">Research</a> ·
  <a href="#projects-and-research-agenda">Projects</a> ·
  <a href="#tools-and-methods">Tools</a> ·
  <a href="#contact-and-collaboration">Contact</a>
</p>

---

## About me

I am an undergraduate economics student at the Federal University of Juiz de Fora (UFJF), Brazil, with interests at the intersection of economic theory, quantitative methods, and scientific computing.

I aim to build a strong foundation in economic theory, mathematics, statistics, econometrics, and programming to investigate economic questions, particularly those concerning the Brazilian economy, inflation, productive structure, and income distribution.

My goal is to pursue graduate studies in Economics and deepen my research experience. Alongside my academic training, I develop software and automation projects that apply data analysis to practical problems.

> Understanding the economy through theory, data, and computation.

<details>
<summary><strong>Academic interests and research questions</strong></summary>

| Field | Research interests |
| :--- | :--- |
| Econometrics and statistics | Inference, time series, forecast evaluation, and empirical validation |
| Macroeconomics | Inflation, monetary policy, economic activity, and indicators |
| Quantitative political economy | Income distribution, economic concentration, and market power |
| Development economics | Productive structure, sectoral linkages, and the Brazilian economy |
| Economic history | Economic development of Brazil and Latin America |
| Scientific computing | Public data, modeling, automation, and reproducibility |

</details>

## Featured research

### [Forecasting Brazilian Monthly Inflation (IPCA) — IMECD](https://github.com/LucasMazzetti/imecd)

**Undergraduate research project · Empirical research · Stage 3 documented**

This project investigates whether machine learning models outperform traditional statistical models in forecasting monthly Brazilian inflation, measured by the Broad National Consumer Price Index (IPCA). It uses IBGE/SIDRA data and out-of-sample evaluation protocols designed to prevent look-ahead bias.

| Models evaluated | Horizons (months) | Window schemes | Forecasts |
| :---: | :---: | :---: | :---: |
| **7** | **1, 2, 3, 6 and 12** | **2** | **10,080** |

**Stage 3 findings:** across 20 comparisons, no statistical evidence of a difference between Ridge/Random Forest and the seasonal autoregressive benchmark was found under the preregistered criterion (Diebold–Mariano test with HLN correction and Holm adjustment). The experiment uses only the historical IPCA series; the findings do not imply that machine learning is inferior in other settings or with additional information.

<p align="center">
  <img src="assets/ipca-results-en.svg" width="100%" alt="RMSE ratios for Ridge and Random Forest relative to seasonal AR: 1.009 to 1.087; adjusted p-values from 0.289 to 1.000" />
</p>

**Explore the project (materials in Portuguese):** [Repository](https://github.com/LucasMazzetti/imecd) · [Stage 3 paper](https://github.com/LucasMazzetti/imecd/blob/main/article/entrega_etapa3/artigo_etapa3.pdf) · [Reproduction notebook](https://github.com/LucasMazzetti/imecd/blob/main/notebooks/03_reproducao_do_autor.ipynb) · [Results](https://github.com/LucasMazzetti/imecd/tree/main/results) · [Methodological decisions](https://github.com/LucasMazzetti/imecd/blob/main/docs/diario_decisoes.md)

<details>
<summary><strong>Methodology, transparency, and reproducibility</strong></summary>

- Monthly IPCA series, 2005–2025; Stage 3 forecast targets from 2014–2025.
- Expanding and rolling windows; out-of-sample comparison.
- Forecast error metrics, Diebold–Mariano tests with HLN correction and Holm adjustment.
- Frozen data with integrity checks, preregistered decisions, automated tests, and an independent verification script.
- Generative AI use documented in the [AI usage log](https://github.com/LucasMazzetti/imecd/blob/main/docs/registro_uso_ia.md), distinguishing AI-assisted implementation, verification, and responsibility for methodological decisions and interpretations.
- Undergraduate coursework; not presented as a journal publication.

</details>

## Projects and research agenda

| Project | Purpose | Status |
| :--- | :--- | :--- |
| [IMECD — IPCA Forecasting](https://github.com/LucasMazzetti/imecd) | Empirical comparison of inflation forecasting models | Public repository; Stage 3 documented |
| `macro_value_engine` | Python-based scientific infrastructure for quantitative political economy research on Brazil | Research agenda in planning |
| `ATARA` | Automation and orchestration of AI-assisted software development workflows, with testing and traceability | In development; private repository |

<details>
<summary><strong>Scientific agenda — macro_value_engine</strong></summary>

A proposed modular and auditable computational infrastructure for studying the Brazilian economy using public data. Planned research topics:

- Input–output matrices and sectoral linkages.
- Income distribution and inequality.
- Employer concentration and monopsony power.
- Financial conditions and economic surplus.
- Distributive policies and working hours.

This is a prospective research agenda; it does not represent published papers or completed findings.

</details>

<details>
<summary><strong>Technology projects and future applications</strong></summary>

Beyond economic research, I am interested in developing automation, data analysis, and decision-support tools. Ideas under consideration include economic intelligence platforms, small-business management tools, and systems supporting operational workflows. These projects complement my academic path.

</details>

## Tools and methods

<p align="center">
  <img src="assets/ferramentas.svg" width="100%" alt="Tools: Python, NumPy, pandas, Matplotlib, Jupyter and Git" />
</p>

| Area | Practice and training |
| :--- | :--- |
| Programming and data | Python, NumPy, pandas, Matplotlib, Jupyter |
| Modeling | Time series, regression, applied machine learning, and forecast evaluation |
| Research engineering | Git, reproducible environments, testing, documentation, and results auditing |
| AI-assisted development | Generative AI tools, with critical review, testing, and usage disclosure |

## Ongoing academic training

I am currently deepening my training in microeconomics, macroeconomics, econometrics, national and social accounting, and mathematics for economics. I am interested in undergraduate research opportunities, research collaborations, and preparation for graduate studies.

## Contact and collaboration

I welcome conversations about economic research, data science, scientific computing, and the development of analytical tools.

<p align="center">
  <a href="https://github.com/LucasMazzetti">GitHub · @LucasMazzetti</a>
</p>

<!-- Add only public contact links you wish to share: LinkedIn, Lattes CV, academic email, ORCID. -->

---

<sub>Economics · Quantitative Methods · Scientific Computing | Juiz de Fora, Brazil</sub>
