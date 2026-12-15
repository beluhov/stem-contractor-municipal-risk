[English](#english) | [Български](#bulgarian)

<a id="english"></a>

# Ranking of Municipalities and Risk Prioritisation of School Projects under Procedure BG-RRP-1.015 "School STEM Environment"

*Based on a portable record of contractor risk from contract data, inspection reports and control files.*

## 1. Installation

The analysis is in one executable notebook, `municipal_stem_risk_analysis.ipynb`, written in English. It runs in **Python 3.13** (the results were obtained with Python 3.13.2) using the dependency version ranges in `requirements.txt` (`numpy`, `pandas`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab municipal_stem_risk_analysis.ipynb
```

The notebook reads `data/manifest.sha256`, which lists the 12 primary input tables with their pinned source addresses and SHA-256 checksums. A table missing from `data/raw/` is fetched once and verified; when the files are already present, no network request is made.

## 2. Data and Methodology

Under procedure `BG-RRP-1.015` ("School STEM Environment", National Recovery and Resilience Plan), €240.5 million (excl. VAT) is spent by more than two thousand schools, while only 499 of them have reports of the Public Financial Inspection Agency (ADFI). The study ranks all 265 municipalities, and all 2,228 school projects, by the risk carried by the contractors they pay.

**Input data.** Three sources, taken from the three pinned source repositories and kept unchanged in `data/raw/`: ISUN 2020 open contract data, classified ADFI inspection reports, and control files obtained under the Access to Public Information Act (FOI), which remain pseudonymised. Seven derived reconciliation tables in `data/raw/reconciliation/` are used only as an external benchmark, never as input to a computation. The results are saved in `data/results/`: `contractor_risk_profiles.csv`, `municipal_risk_ranking.csv`, `project_risk_forecasts.csv` and `validation_summary.csv`.

**Method.**
1. The sources are verified, harmonised into six relational tables and linked by contractor, school and municipality.
2. Contract signals, inspection findings and control misses are mapped to common kinds of violation. For one kind the larger count of the sources is taken, and different kinds are added, so that no violation is counted twice.
3. The count without the inspection data is tested against what inspections find (seven tests with Benjamini–Hochberg correction, permutation checks and AUC).
4. Each contractor is scored by its place in the ordering by number of violations, divided by the number of contractors with data. The scores are weighted by the value of the contracts to give the **risk per euro paid**, by which municipalities and projects are ranked and divided into categories.

**Legal and ethical note.** All relationships are associative, not causal. The risk counts and categories are tools for prioritising ex-ante financial control; they do not prove a violation and do not accuse any school, municipality, contractor or natural person. No personal data are processed: FOI schools and contracts are linked only by company ID and region, and personal names in ADFI verbatim texts remain masked.

## 3. Main Findings

**The risk is not a proven violation.** The ranking shows where money goes to contractors with accumulated signs of risk, not violations found in a municipality.

- **The market is concentrated.** 18 suppliers (the top 1%) hold 54.2% of the contracted value, so risk is recorded per contractor and follows it between municipalities.
- **Three sources, one count.** The sources describe largely different things (Spearman correlation 0.21 between ISUN signals and FOI control misses, 0.27 with ADFI findings). Combined, they give 4,342 violations and signals (1,336 from ISUN, 37 added by the FOI files and 2,969 added by ADFI) for 573 of the 1,755 contractors. For 1,182 contractors there is no data, which does not mean that they have no violations.
- **What the score is associated with.** Without the inspection data it is associated with which schools are inspected (OR 1.33) and which contractors are named in findings (AUC 0.77). It separates inspected schools with a violation from those without only weakly (AUC 0.60), and no association is shown with the number or type of violations or at municipal level.
- **Municipalities and projects.** All 265 municipalities are ranked (43 Critical, 10 High, 105 Moderate, 106 Low, one without risk data) and so are all 2,228 school projects (430 Critical, 10 High). Small municipalities with few contracts rank first.
- **Limit.** The final ranking, which includes the ADFI findings, has not been checked against independent data.

![Exposure of contractors and Pareto concentration](fig/F4_2_contractor_exposure_pareto_EN.png)

*Figure 4.2: Value and number of contracts per contractor, with and without the top 1%, and Pareto concentration of the budget. Source: ISUN 2020 open data, ADFI inspection reports and FOI control files.*

![Contractor risk categories](fig/F7_4_contractor_risk_categories_EN.png)

*Figure 7.4: Contractor risk categories: number of contractors (Panel A) and share of the contracted value (Panel B). Source: ISUN 2020 open data, ADFI inspection reports and FOI control files.*

![Cases with and without a finding](fig/F8_1_cases_with_and_without_finding_EN.png)

*Figure 8.1: Separation of cases with and without a finding by the scores without inspection data (Panel A: named contractor; Panel B: inspected schools). Source: ISUN 2020 open data, ADFI inspection reports and FOI control files.*

![Municipal risk ranking](fig/F9_1_municipal_risk_ranking_EN.png)

*Figure 9.1: Risk per euro paid and risk category of all 265 municipalities. Source: ISUN 2020 open data, ADFI inspection reports and FOI control files.*

---

<a id="bulgarian"></a>

# Класиране на общините и рисково приоритизиране на училищните проекти по процедура BG-RRP-1.015 „Училищна STEM среда“

*На основата на преносим запис за риска на изпълнителите от данни за договори, доклади от инспекции и файлове за контрол.*

## 1. Инсталация

Анализът е в една изпълнима тетрадка — `municipal_stem_risk_analysis.ipynb`, написана на английски език. Тя работи в **Python 3.13** (резултатите са получени с Python 3.13.2) с диапазоните от версии на библиотеките в `requirements.txt` (`numpy`, `pandas`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab municipal_stem_risk_analysis.ipynb
```

Тетрадката чете `data/manifest.sha256`, който изброява 12-те първични входни таблици с фиксираните адреси на източниците и контролните суми SHA-256. Липсваща в `data/raw/` таблица се изтегля еднократно и се проверява; когато файловете вече са налични, не се правят мрежови заявки.

## 2. Изходни данни и методически подход

По процедура `BG-RRP-1.015` („Училищна STEM среда“, Национален план за възстановяване и устойчивост) повече от две хиляди училища изразходват 240,5 млн. € без ДДС, а само за 499 от тях има доклади на Агенцията за държавна финансова инспекция (АДФИ). Изследването класира всичките 265 общини и всичките 2 228 училищни проекта по риска, който носят изпълнителите, на които плащат.

**Изходни данни.** Три източника от трите фиксирани хранилища, запазени непроменени в `data/raw/`: отворените данни за договорите от ИСУН 2020, класифицираните доклади от инспекции на АДФИ и файловете за контрол, получени по Закона за достъп до обществена информация (ЗДОИ), които остават псевдонимизирани. Седем производни таблици за съпоставка в `data/raw/reconciliation/` служат само като външен еталон и никога не са вход на изчисление. Резултатите се записват в `data/results/`: `contractor_risk_profiles.csv`, `municipal_risk_ranking.csv`, `project_risk_forecasts.csv` и `validation_summary.csv`.

**Методически подход.**
1. Източниците се проверяват, хармонизират в шест релационни таблици и се свързват по изпълнител, училище и община.
2. Договорните сигнали, констатациите от инспекции и пропуснатите при контрола нарушения се съпоставят към общи видове нарушения. За един вид се взема по-големият брой от източниците, а различните видове се събират, така че нито едно нарушение не се брои два пъти.
3. Броят без данните от инспекциите се сравнява с това, което инспекциите установяват (седем теста с корекция на Benjamini–Hochberg, пермутационни проверки и AUC).
4. Всеки изпълнител получава оценка — мястото си в подредбата по брой нарушения, разделено на броя на изпълнителите с данни. Оценките се претеглят със стойността на договорите, за да се получи **рискът на платен евро**, по който общините и проектите се класират и разделят на категории.

**Правна и етична бележка.** Всички връзки са асоциативни, не причинно-следствени. Броят и категориите на риска са инструмент за приоритизиране на предварителния финансов контрол; те не са доказателство за нарушение и не обвиняват конкретно училище, община, изпълнител или физическо лице. Не се обработват лични данни: училищата и договорите от ЗДОИ се свързват единствено по ЕИК на изпълнителя и по област, а личните имена в дословните текстове на АДФИ остават маскирани.

## 3. Основни изводи

**Рискът не е доказано нарушение.** Класирането показва къде отиват парите към изпълнители с натрупани признаци на риск, а не нарушения, установени в общината.

- **Пазарът е концентриран.** 18 доставчици (топ 1%) държат 54,2% от договорената стойност, затова рискът се записва за всеки изпълнител и го следва от община в община.
- **Три източника, едно броене.** Източниците описват до голяма степен различни неща (корелация на Спирмън 0,21 между сигналите от ИСУН и пропуснатите при контрола нарушения от ЗДОИ и 0,27 с констатациите на АДФИ). Събрани, те дават 4 342 нарушения и сигнала (1 336 от ИСУН, 37 добавени от файловете по ЗДОИ и 2 969 добавени от АДФИ) за 573 от 1 755 изпълнители. За 1 182 изпълнители няма данни, което не означава, че нямат нарушения.
- **С какво е свързана оценката.** Без данните от инспекциите тя е свързана с това кои училища се проверяват (OR 1,33) и кои изпълнители се посочват в констатациите (AUC 0,77). Проверените училища с нарушение се отделят от тези без нарушение само слабо (AUC 0,60), а връзка с броя или вида на нарушенията и на ниво община не се показва.
- **Общини и проекти.** Класирани са всичките 265 общини (43 с критичен, 10 с висок, 105 с умерен и 106 с нисък риск, една без данни за риск) и всичките 2 228 училищни проекта (430 с критичен и 10 с висок риск). Малките общини с малко договори са първи в подредбата.
- **Ограничение.** Крайното класиране, което включва констатациите на АДФИ, не е проверено с независими данни.

![Експозиция на изпълнителите и концентрация по Парето](fig/F4_2_contractor_exposure_pareto_BG.png)

*Фигура 4.2: Стойност и брой договори на изпълнител, със и без топ 1%, и концентрация на бюджета по Парето. Източник: отворени данни от ИСУН 2020, доклади на АДФИ и файлове за контрол по ЗДОИ.*

![Категории на риска за изпълнителите](fig/F7_4_contractor_risk_categories_BG.png)

*Фигура 7.4: Категории на риска за изпълнителите: брой изпълнители (Панел А) и дял от стойността на договорите (Панел Б). Източник: отворени данни от ИСУН 2020, доклади на АДФИ и файлове за контрол по ЗДОИ.*

![Разграничаване на случаите със и без констатация](fig/F8_1_cases_with_and_without_finding_BG.png)

*Фигура 8.1: Разграничаване на случаите със и без констатация по оценките без данни от инспекции (Панел А: посочен изпълнител; Панел Б: проверени училища). Източник: отворени данни от ИСУН 2020, доклади на АДФИ и файлове за контрол по ЗДОИ.*

![Класиране на общините по риск](fig/F9_1_municipal_risk_ranking_BG.png)

*Фигура 9.1: Риск на платен евро и категория на риска на всичките 265 общини. Източник: отворени данни от ИСУН 2020, доклади на АДФИ и файлове за контрол по ЗДОИ.*
