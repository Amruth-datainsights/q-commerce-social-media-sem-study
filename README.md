# Effectiveness of Social Media Marketing on Brand Awareness and Purchase Intention

Master of Business Administration (MBA) dissertation repository for **Amruth Sagar M** (`P18ET24M015036`), submitted to **M. P. Birla Institute of Management (MPBIM)**, affiliated with **Dr. Manmohan Singh Bengaluru City University** (2024–2026)
## Overview

This study empirically investigates how five dimensions of **Social Media Marketing Activities (SMMAs)**—Entertainment (`ENT`), Interaction (`INT`), Trendiness (`TRE`), Customization (`CUS`), and Word of Mouth (`WOM`)—influence **Brand Awareness (`BA`)** and **Purchase Intention (`PI`)** among Quick-Commerce (Q-commerce) consumers in Bengaluru (primarily Whitefield and surrounding areas), evaluating Brand Awareness as a mediating variable.

- **Sample Size:** $N = 320$ valid respondents (aged 18+, 95% confidence level, ~5.5% margin of error)
- **Data Collection:** Structured 5-point Likert questionnaire (35 construct items across 7 latent variables) via Google Forms
- **Analytical Stack:** Microsoft Excel, Power BI, JASP, and RStudio (EFA, CFA, SEM, mediation analysis, multiple linear regression)
- **Turnitin Similarity Report (in document):** 20% overall similarity (106 pages, 25,325 words, submitted Sep 15, 2026)

## Key Sample Highlights

- **Demographics:** 64.06% Male (205), 35.94% Female (115); 44.69% aged 18–24 (143), 32.50% aged 25–34 (104)
- **Usage Frequency:** 45.94% Weekly (147), 25.94% Daily (83)
- **Most Used Platforms:** Blinkit (35.63%), Zepto (30.31%), Swiggy Instamart (15.94%), BigBasket (13.13%), Others (5.00%)

## Measurement & Model Fit Summary

- **Reliability:** Overall Cronbach's $\alpha = 0.9350$ (35 items); construct $\alpha$ and McDonald's $\omega$ between `0.8683` and `0.9055`
- **EFA:** $\text{KMO} = 0.927$, Bartlett's $\chi^2 = 6405.770$ ($df = 595$, $p < 0.001$), 7 factors explaining **61.25%** of total variance
- **CFA / SEM Fit:** $\chi^2 = 532.21$ ($df = 539$, $p = 0.574$), $\text{CFI} = 1.000$, $\text{TLI} = 1.001$, $\text{NFI} = 0.9204$, $\text{RMSEA} = 0.000$, $\text{SRMR} = 0.03408$
- **Convergent & Discriminant Validity:** All $\text{AVE} \in [0.5699, 0.6577]$; all $\text{HTMT} \in [0.3275, 0.5974]$
- **Explained Variance ($R^2$):** Brand Awareness = **28.0%**, Purchase Intention = **48.5%**

## Key Findings

- **Direct SEM Hypotheses:** **6 of 11** supported:
  - Predictors of Brand Awareness: `WOM` ($\beta = 0.261, p = 0.001$), `TRE` ($\beta = 0.216, p = 0.004$), `CUS` ($\beta = 0.124, p = 0.048$)
  - Direct predictors of Purchase Intention: `WOM` ($\beta = 0.337, p < 0.001$), `BA` ($\beta = 0.255, p < 0.001$), `ENT` ($\beta = 0.150, p = 0.016$)
  - `INT` did not show significant direct effects on either `BA` or `PI`.
- **Mediation Hypotheses:** **2 of 5** supported (selective mediation via Brand Awareness):
  - `TRE -> BA -> PI` ($\beta = 0.058, p = 0.012$)
  - `WOM -> BA -> PI` ($\beta = 0.071, p = 0.005$)

## Repository Contents (Suggested Structure)

```text
.
├── README.md
├── Emperical Investigation of SMM Effectiveness Among Q-Commerce Users.pdf         # Full thesis report, appendices, questionnaire, and Turnitin pages
