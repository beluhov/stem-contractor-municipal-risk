# Self-Assessment

Project: *Ranking of Municipalities and Risk Prioritisation of School Projects under Procedure BG-RRP-1.015 "School STEM Environment"*, built on a portable record of contractor risk from contract data, inspection reports and control files. Deliverable: `municipal_stem_risk_analysis.ipynb` and the repository around it. The scores follow the six criteria of the project guidelines. Each score comes with the evidence an examiner can check in the notebook, and the last sections list what remains open and how the minimum criteria are met.

| # | Criterion | Scale | Score |
|---|---|---|---|
| 1 | Problem understanding, formulation and significance | 0–15 | 15 |
| 2 | Writing layout | 0–20 | 20 |
| 3 | Mathematical understanding and research | 0–15 | 15 |
| 4 | Code quality | 0–15 | 15 |
| 5 | Methods; data handling, analysis, processing | 0–20 | 20 |
| 6 | Communication | 0–15 | 15 |
| | Total | 0–100 | 100 |

## Prior Research: Processed Data Carried Forward

The research problem starts from the results of four earlier repositories. The data of repositories (2), (3) and (4) are **already processed data**, which the present study **processes further**; repository (1) is research background only.

1. **General trends** — https://github.com/beluhov/stem-collusion-npvu (Beluhov, 2026c): the submitted project for *'Math Concepts for Developers'*, with which general trends in the data were examined. It is **an earlier project**, handed in for a previous course; repositories (2), (3) and (4) below were **made during the present course**.
2. **Inspection findings** — https://github.com/beluhov/adfi-violations-classification (Beluhov, 2026d): classifies public procurement and financial control findings from **560 inspection reports** of the Public Financial Inspection Agency (ADFI) for general education schools under the procedure, published from **August 2024 to October 2026**. Scanned images are processed via reading and verification of extracted elements by LLMs (using local model `Qwen-3.8` and `Claude 5.5`).
3. **Ex-ante indicators in open data** — https://github.com/beluhov/stem-public-data-indicators (Beluhov, 2026b): measures ex-ante financial control indicators verifiable prior to commitment in open data from ISUN 2020 (*EUMIS 2020*) for the procedure, across the complete population of projects and contracts (2,228 projects in 2,227 schools; 11,128 contract rows worth €240,494,471.77 excl. VAT). Public data were used, and processing was carried out using LLMs (`Gemini 4` and `Claude 5.5`).
4. **Documented ex-ante control** — https://github.com/beluhov/ex-ante-legality-control-foi (Beluhov, 2026a): evaluates documented ex-ante legality control in public procurement under the procedure on a pseudonymized corpus of documents under the Access to Public Information Act (FOI / *ЗДОИ*), provided by **322 schools** (**278 with contracts**; **1,395 contracts**; **2,492 control actions**; **7,629 payment records**; **€28,062,137.01 excl. VAT** across **1,233 priced contracts**). Processed unstructured information was digitized using text recognition models (`Windows OCR` and `RapidOCR`) and verified with `Gemini 2.5` and `Gemini Decision 1`.

The empirical data of the present study come **only** from repositories (2), (3) and (4). Repository (1) supplies no data.

## 1. Problem understanding, formulation and significance (15)

- Section 1 states the problem in numbers: 2,227 schools manage 2,228 projects in all 265 municipalities, 2,223 projects have contracts worth €240.5 million excl. VAT, and only 499 schools have an ADFI report. The significance is the allocation of scarce control capacity.
- The central question is one sentence: how can the traces of a contractor in three sources be added up without counting the same violation twice, and is a score built on the sum associated with what inspections later find.
- Three objectives are stated and answered in Section 10: the risk of all 1,755 contractors, the ranking of all 265 municipalities, and the ranking and categories of all 2,228 school projects.
- The translation into mathematics is explicit: a case is a school, a contractor and a kind of violation; the count takes the larger count of the sources for one kind and adds different kinds; the contractor score is a rank divided by the number of contractors with data; the unit measure is a value-weighted risk per euro paid.
- A similar solution, the Corruption Risk Index of Fazekas, Poltoratskaia and Tóth (2023), is compared side by side with its advantages and disadvantages.
- The known constraints are stated: contractors without data are unassessed, FOI files link only by company ID and region, inspections are not a random sample, and the final ranking is not checked against independent data.

## 2. Writing layout (20)

- The study has a title, subtitle, abstract with a keyword line, a legal and ethical disclaimer, a linked table of contents, eleven numbered sections, a glossary and a Harvard reference list of 42 sources.
- Section 10 gives results by objective, an overall conclusion and seven numbered limitations; Section 11 is a glossary of the terms used.
- The study includes 15 numbered figures and ten numbered tables (with sub-tables 1a, 1b and 4b). Each figure has a title with its number, and each is followed by an interpretation. A note on numbering explains that figure numbers follow the full analysis.
- All money is reported in EUR, with BGN where the law uses it.
- The printed outputs read as text or tables, and every table and figure is followed by an interpretation, so the study can be read without the code.
- The notebook is self-contained.

### Length of the text

The text has already been shortened to the extent that the analysis allows. **Any further shortening damages the analysis and makes the text unreadable for a general audience.** The study combines three sources with different logic, a counting rule, eight pre-specified tests, two scores and three results tables. Each of these needs its definition, the reason for the choice and the reading of the result, so that a reader who is not a statistician can follow how a number was obtained and what it does not show. Removing the definitions, the interpretations or the stated limits would leave numbers that cannot be read and conclusions that cannot be checked, and the argument would no longer follow from one step to the next.

## 3. Mathematical understanding and research (15)

- Section 1 gives the formulas of the count of violations $R_v$, the contractor score $s_v = \text{rank}(R_v)/N$ and the risk per euro paid $\bar s_u$, with the reason for each choice. Section 9 repeats them with the normalisation argument (OECD and European Commission Joint Research Centre, 2008).
- Section 6 states eight tests in advance, each with H0, H1 (two-sided) and the expected direction; seven are computed and test 8 is stated as not computed, with the reason. It uses logistic, conditional logistic and Poisson regression, Kruskal–Wallis, Fisher's exact and Mantel–Haenszel tests, clustering or resampling by municipality, and Benjamini–Hochberg control of the false discovery rate.
- Alternatives are shown side by side: the two scores "ISUN" and "ISUN + FOI", tests without and with a control for the number of contracts, and a sum over contractors against the risk per euro paid (Section 10.7, limitation 7).
- All 42 sources are listed in the references and cited in the text (legal acts, statistical methods, the related literature and the four earlier repositories).

## 4. Code quality (15)

- The seed is fixed (`SEED = 42`), and every path is relative to the project folder (`data/`, `data/raw/`, `data/results/`).
- The notebook has 30 code cells and about 2,300 lines of code, with 45 functions; 28 carry type annotations, 18 carry docstrings, and the code uses 47 assertions that fail fast on a wrong checksum, shape, count or key.
- Every input table is checked against `data/manifest.sha256` (SHA-256 and the number of rows and columns), and the results are saved as four CSV files in `data/results/`.
- The code uses `numpy` and `pandas`, with `scipy`, `statsmodels` and `scikit-learn` for the statistics and `matplotlib` for the figures, with the version ranges in `requirements.txt`.
- The notebook runs from the first cell to the last without an error output; the saved version has none.

## 5. Methods; data handling, analysis, processing (20)

- **Data.** Three independent sources (ISUN 2020 contracts, ADFI inspection reports, FOI control files) in 12 primary tables, verified by SHA-256 and shape. Seven derived reconciliation tables are used only as an external audit benchmark, never as input. Table 1 and Table 1b reconcile the counts and list the 12 stages of the transformation log.
- **Harmonisation.** Currency and VAT are normalised per project, contractors are keyed by a valid company ID, and the six relational tables pass primary-key, foreign-key and budget checks (Section 3, Table 2).
- **Descriptive analysis.** Pareto concentration and the Herfindahl–Hirschman index (18 suppliers hold 54.2% of the value), a dictionary of 45 kinds of violation, and descriptive TF-IDF profiling of the contractors (Section 4).
- **Checks.** Seven pre-specified tests, ROC checks of both scores against the named contractor and the inspected schools, a permutation null for the audit trade-off, and confidence intervals (Sections 6 and 8).
- **Results.** Rankings of all 1,755 contractors, all 265 municipalities and all 2,228 projects, with categories based on the 40th and 80th percentiles of the risk per euro.
- **Negative results.** Results that do not support a hypothesis are reported as such: test 2 gives no conclusion, tests 3, 5, 6 and 7 are not rejected, and no association is shown at municipal level (rank correlation 0.04).

## 6. Communication (15)

- The abstract and Section 10 answer the question in numbers: 4,342 violations and signals for 573 of the 1,755 contractors; 43 Critical, 10 High, 105 Moderate and 106 Low municipalities, and one without data; 430 Critical and 10 High projects.
- Section 10 states what the score is and is not associated with: inspected schools score higher (OR 1.33) and the contractors named in findings stand apart (AUC 0.77), but no association is shown with the number or type of violations. It gives an overall conclusion, seven limitations and the next step: a check against inspection reports published after those used here.
- The README summarises the installation, the data, the method and the main findings, with four figures, in English and Bulgarian.
- The text says that the ranking shows where money goes to contractors with accumulated signs of risk, not violations found in a municipality, and uses neutral language. The disclaimer, the pseudonymisation of the FOI files and the masking of personal names cover integrity and lawfulness.

## Open points that an examiner may weigh

- The notebook remains long (about 10,900 words of text and 2,300 lines of code), because the methods are documented in full (see "Length of the text").
- The final ranking, which includes the ADFI findings, has **not** been checked against independent data; the checks concern only the scores without the inspection data.
- The measure for municipalities and projects was changed from a sum over contractors to the risk per euro after the results for the sum had been seen (Section 10.7).
- Small municipalities with few contracts rank first.
- Test 2 (the named contractor inside one school) gives no conclusion: it rests on 33 informative schools.
- Not every function carries a docstring and a type annotation, and 130 lines of code are longer than 120 characters.
- The inspected schools are not a random sample, and the FOI files cover 322 schools in 9 regions.

## Compliance with the minimum criteria

- **4.5 Legal requirements.** The data are public records or pseudonymised files; no personal data are kept, and personal names in the verbatim ADFI texts stay masked. The notebook makes no network request when the input tables are already present locally.
- **4.6 Functional code.** The notebook runs from the first cell to the last with a fixed seed and no error output.
- **4.7 Deliverables.** The notebook, `README.md`, `SELF_ASSESSMENT.md`, `requirements.txt`, `LICENSE.txt`, the input and result tables in `data/` and the figures in `fig/` are in the repository.
- **4.8 Project guidelines.** The repository has more than ten meaningful commits, one for each stage of the build; the study uses three independent data sources on a single topic, and this document is the self-assessment.
- **4.9 Academic integrity.** All sources are documented and credited in the 42 references; the earlier repositories are named, and (1) is marked as an earlier project.
