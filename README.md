# Health-System-Performance-pre-mid-and-after-Covid
November, 2026 Onyx DataDNA Challenge (with a simulated dataset)

# Health System Performance Monitor: Who Recovered After the Pandemic?

## Project Overview
This project reviews how 32 countries' health systems coped with the COVID-19 pandemic between 2018 and 2024, and who recovered afterwards. It was built for the Onyx Data DataDNA November 2026 challenge, where it scored 19 out of 20 (Storytelling 5/5, Design 5/5, Insights 5/5, Technical 4/5).

I took the role of an analyst reporting to a policy board that decides where health funding goes and how many staff to hire. The board doesn't want spreadsheets. It wants clear answers, a number behind every claim, and honesty about what the data can and can't prove.

The report was built in Power BI, and every headline number was checked a second time in MySQL.

## Table of Contents
* [Ask](ask)
* [Prepare](#prepare)
* [Tools](#tools)
* [Process](#process)
* [Analyze](#analyze)
* [Share](#share)
* [Act](#ask)
  
## Ask
### The Business Task

Give the board a clear, evidence-led review of how 32 health systems coped with the pandemic: **who recovered and who did not,** and what the longer-running trends in staffing and disease mean for future funding and workforce decisions.

### Stakeholders
* **The board of an international health policy unit:** senior decision-makers who set funding and workforce plans.
* **Health planners and analysts** who need to trust and reproduce every figure.
  
### The Questions the Board Asked
* **The shock:** how badly were hospitals stretched by COVID, and for how long?
* **The recovery:** who cleared their waiting lists for planned operations, and who did not? (Spotlight: the UK, the Nordic countries plus Germany, and the European Union.)
* **The people:** did staff burn out, and does burnout go with unfilled posts?
* **The long game:** which slow disease trends (heart disease, diabetes and cancer) must be planned for?

I broke these four themes into **13 specific questions,** each tied to the decision it supports.

## Prepare
### The Dataset

The data was provided by Onyx Data for the DataDNA November 2026 challenge. It is a **synthetic dataset modelled on real country reference data** from the World Bank, the World Health Organization and the Organisation for Economic Co-operation and Development. The country names and background facts are real, but every health, staffing and spending figure is simulated. So the findings describe this scenario, not the real world.

It contains five tables in a star layout:

* **Two tables of measurements:** quarterly health-system performance (5,936 rows: 212 regions × 28 quarters) and yearly staff surveys (1,484 rows: 212 regions × 7 years).
* **Three label tables:** countries (32), quarters with the pandemic phase already marked (28), and fictional health regions (212).

**Credit:** DataDNA November 2026 challenge (synthetic data), licensed under Creative Commons Attribution 4.0.

### Data Quality Check (ROCCC)
* **Reliable:** yes for analysis. There were no errors, duplicates or broken links.
* **Original:** partly. The background facts are real; the health figures are simulated.
* **Comprehensive:** yes. It covers 32 countries on six continents, before, during and after the pandemic.
* **Current:** yes. It runs to the end of 2024.
* **Cited:** yes. The sources and license are named.

**A note on diligence:** the first version of the dataset the organisers released was faulty. Every value was random noise and some keys were duplicated. I spotted this while profiling the data, reported it, and Onyx confirmed it, withdrew the file and released a corrected version.

## Tools
* **Power BI:** data cleaning (Power Query), data modelling, Data Analysis Expressions (DAX) measures and the report design.
* **MySQL:** independent validation of every headline number, using the same raw files.
  
## Process
I prepared the data in three steps.

1. **Loaded and typed the data carefully.** Every column type was set deliberately, and quality was checked across the full dataset, not just a sample.
2. **Built a clean data model.** The two measurement tables sit in the middle with the three label tables around them, and filters flow one way only. One link was deliberately switched off, because the data offered two routes to the same country and Power BI needs exactly one. I then proved that switching it off lost nothing.
3. **Proved every row was accounted for.** I built a checks page confirming the row counts, that every region appears exactly once per quarter, and that every link between tables works. The same checks were then repeated in MySQL, and both tools agreed.

[See SQL Queries Here](https://drive.google.com/file/d/1WkFev-cKWS9MPWEa-57Eaaxm5SVSZ-yS/view?usp=sharing)

## Analyze

For each of the 13 questions, I calculated the answer in Power BI, calculated it again in MySQL, and only kept it when both matched. Here's what the data showed.

Intensive care took the biggest hit and recovered fully. Intensive care beds went from 72.3% full before the pandemic to 81.8% at its peak, so about a third of the spare capacity disappeared. By 2023, occupancy was back to normal.
1. **The poorest systems were hit about twice as hard.** Intensive care pressure rose by about 15 to 17 points in low- and lower-middle-income countries, against about 8 points in high-income countries. Less spare room meant the same storm filled them faster.
2. **Emergency care got worse after the peak, not during it.** The share of emergency patients seen within 4 hours fell furthest in the Recovery phase, reaching a low of 64.6% in 2022, and it was still about 9 points below normal at the end of 2024. The crisis "ending" did not mean the system was back to normal.
3. **Waiting lists nearly doubled almost everywhere.** Waits for planned operations went from about 9 weeks in 2019 to 17 weeks in 2021. In 23 of the 32 countries, the rise was of a similar size.
4. **The recovery split.** Sweden, Norway, Denmark, Finland and Germany were back close to their 2019 waits by late 2022. The UK went the other way: before the pandemic its waits were 13% shorter than the European Union's, but by 2024 they were 35% longer, and double the UK's own 2019 level.
5. **Spending did not explain the UK's slower recovery.** The UK spent about 14% less per person than the European Union, and that gap stayed exactly the same every year. If spending alone were the cause, the gap would have changed.
6. **Staffing pressures moved alongside the slow recovery.** Staff burnout rose every year to a peak in 2022. Regions with more unfilled posts tended to have more burnout (a moderate link, with a correlation of 0.58). The UK's share of empty posts went from about 1.5 times the European Union's to about 1.9 times, and UK burnout eased only half as fast as in other rich countries.
7. **Chronic disease is a slow, steady tide.** Heart disease and diabetes rose by about 0.1 to 0.2 percentage points a year in every world region, with no pandemic effect at all.
8. **"Recorded" is not the same as "real".** Recorded cancer rose in rich countries but fell in the poorest. A cancer only counts if it is diagnosed and registered, so the fall more likely signals missed diagnoses than less disease.

[See SQL Queries Here](https://drive.google.com/file/d/1WkFev-cKWS9MPWEa-57Eaaxm5SVSZ-yS/view?usp=sharing)

## Share

The report has eight pages, following the board's questions: **Overview, Pandemic Shock, Elective Recovery, Health Spending, Workforce, Disease Trends, Board Plan and Method Notes.**

Overview Pandemic Shock Elective Recovery Health Spending Workforce Disease Trends Board Plan Method Notes
<img width="1327" height="747" alt="image" src="https://github.com/user-attachments/assets/84cba9c1-23e4-4d7a-8f2d-41318a54b55e" />



### Abbreviations Used in the Report:

* **ICU:** Intensive Care Unit
* **ED:** Emergency Department
* **EU:** European Union (the 10 member countries in the data; the UK is not one)
* **WHO:** World Health Organization
* **pts:** percentage points
* **pts/yr:** percentage points per year
* **r:** correlation, a measure from −1 to +1 of how closely two things move together
* **×:** "times", as in a ratio (1.35× = 35% higher)
* **Q1–Q4:** the four quarters of the year
  
### Key Design Features
* **Every chart title is a finding,** for example "Intensive care bounced back; emergency care didn't", so the reader never has to work out what a chart means.
* **One key-finding card and three headline numbers on every page,** so a busy reader can skim the whole story.
* **Colour has a job:** teal for the focus, grey for comparison, and coral only for warnings.
* **The pandemic period is shaded** on trend charts, so the timeline explains itself.
* **A Method Notes page** records how every headline number was measured, so anyone can reproduce it.
* **Sidebar navigation** and the required footer, "Synthetic data, DataDNA November 2026 challenge.", on every page.
  
## Act
### Executive Summary
The illness and the intensive care pressure have passed. Emergency care, UK waiting lists and UK staffing have not recovered. Of everything measured, **staffing, not spending,** changed alongside the UK's slower recovery.

### Recommendations

1. **Keep funding emergency-care recovery beyond 2024.**

* **The Data:** emergency 4-hour performance was at its worst two years after the pandemic peak, and was still 9 points below normal at the end of 2024.
* **The Action:** treat emergency care as an unfinished recovery, not a closed crisis.

2. **Make staff retention and recruitment the priority.**

* **The Data:** burnout and unfilled posts move together, the UK's vacancy gap with the European Union widened, and UK burnout eased at half the pace of its peers.
* **The Action:** invest in keeping and recruiting staff, especially in the UK.

3. **Target UK planned-operation capacity, and learn from the fast recoverers.**

* **The Data:** UK waits were double their 2019 level in 2024, while Sweden, Norway, Denmark, Finland and Germany had recovered by late 2022.
* **The Action:** study how those five countries cleared their backlogs, and direct backlog funding to the UK.

4. **Build diagnostic capacity in lower-income countries.**

* **The Data:** recorded cancer is falling in the poorest countries, most likely because fewer cases are being diagnosed.
* **The Action:** strengthen testing and cancer registries before using these figures to plan services.
  
### Next Steps
* Adjust heart disease and cancer rates for population age, so countries can be compared fairly.
Add a Country Explorer page, so the board can look up any single country in one place.
* Show every country's measured yearly trend directly on the disease charts.
  
### Analyst's Final Note
The data shows clearly **what** happened, but it cannot prove **why**. Throughout the report, I separated the two: every link between staffing and recovery is presented as where the board should look first, not as a proven cause. Good analysis tells decision-makers what the numbers support, and is honest about where they stop.
