# Proposal

I used GPT-6.1 Sol while structuring my proposal. I used the prompts
below:

1.  I think age, sex, race, education, and smoking status may be related
    to each other and could affect my analysis of the association
    between BMI and systolic blood pressure. Does this concern make
    sense? Could you give me some ideas to consider?

2.  I’m planning to use a random-intercept model with nlme::lme to
    examine how log mortality rates are associated with region and year,
    grouping observations by state. Does this approach make sense for my
    dataset? Are there any potential issues I should consider?

3.  Can you review my draft proposal for grammar and clarity while
    preserving my original research questions and analysis plan?

**To: BST260 Teaching Team, Fall 2026**

For my final project, I plan to work with two kinds of public health
data: measurements from individual survey participants and annual
mortality summaries for states. I will use NHANES to study the
relationship between BMI and systolic blood pressure, and CDC homicide
data to examine geographic differences and changes over time. Each
analysis will have its own research question.

## 1. NHANES:

**Research question:** Among adults aged 40 and older in the NHANES
dataset, how is BMI associated with systolic blood pressure after
accounting for age, sex, race, education, smoking status, and survey
cycle?

My research question was motivated by a study that found a positive
association between BMI and systolic blood pressure in the Health Survey
for England ([Bann et al. 2021](#ref-BMI2021)). I will use the `NHANES`
dataset from the `NHANES` R package, covering the 2009–2010 and
2011–2012 survey cycles. The unit of analysis will be a participant
record, restricted to adults aged 40 and older. The source survey covers
the civilian, non-institutionalized U.S. population during that period.
Following the [package
documentation](https://cran.r-project.org/web/packages/NHANES/refman/NHANES.html),
I will treat the dataset approximately as a simple random sample. I plan
to discuss how resampling and repeated participant IDs may affect the
confidence intervals.

The main exposure will be `BMI`, measured continuously in kg/m² and
scaled it to represent a five-unit difference. The outcome will be
`BPSysAve`, a continuous measure of systolic blood pressure in mm Hg.
Before examining the associations, I will specify age, sex (`Sex`), race
(`Race1`), education, smoking status, and survey cycle as adjustment
variables. Age and sex may be related to both BMI and blood pressure,
while education and race may reflect differences in social circumstances
and healthcare access. Smoking may also confound the relationship
between BMI and blood pressure. I will include survey cycle to account
for differences between the two survey periods.

I will model age continuously, centered at 50, and code education,
race/ethnicity, sex, and survey cycle as categorical variables. Smoking
status will have three categories: never smokers (`Smoke100 == "No"`),
former smokers (`Smoke100 == "Yes"` and `SmokeNow == "No"`), and current
smokers (`Smoke100 == "Yes"` and `SmokeNow == "Yes"`). A skipped
`SmokeNow` response for someone who never smoked will therefore not be
counted as missing smoking status. Missing BMI and other unresolved or
missing responses will remain missing. I will report how many
participants are excluded because of missing data for each variable and
compare the included and excluded groups using available information to
see whether the exclusions could bias the results.

I will add a BMI-by-sex interaction to see whether the association
differs by sex. I will examine residual-versus-fitted and normal Q–Q
plots and check whether unusual observations strongly affect the
estimates. I will discuss limitations related to the cross-sectional
design, missing data, and unmeasured factors such as blood pressure
medication use. The results will describe associations rather than the
effect of changing a person’s BMI.

## 2. CDC:

**Research question:** How do age-adjusted homicide mortality rates
differ across U.S. Census regions, and how have those differences
changed from 2014 through 2024?

My research question was motivated by a study that found substantial
differences across U.S. states in firearm homicide mortality trends from
2014 to 2019 ([Smart et al. 2022](#ref-Death2022)). I will use
`cdcmurd`, available through `data(cdcmurd, package = "finalproject")`.
Its original source is the [CDC/NCHS Homicide Mortality
resource](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html).
The dataset includes annual state death counts and age-adjusted
mortality rates per 100,000 people. I will focus on the continuous
2014–2024 series and document the source, extraction date, and available
years.

The unit of analysis will be a state-year for the 50 states, with
Washington, D.C., described separately. The main explanatory variable
will be Census region, coded as Northeast, Midwest, South, or West by
matching state identifiers to R’s `state.region`. The outcome will be
`Death.Rate`, a continuous age-adjusted homicide mortality rate per
100,000 people.

Calendar year will be a prespecified categorical adjustment variable
because homicide rates may change nationally over time. The published
rates already adjust for age. Missing or unreliable rates will be
excluded and reported by state and year. I will check apparent zero
rates against the CDC source before deciding how to handle them.

I will present descriptive statistics, regional trends, and maps. I will
compare a linear mixed-effects model for log mortality rates using
[`nlme::lme`](https://rdrr.io/pkg/nlme/man/lme.html) with a Gamma
generalized linear mixed-effects model (GLMM) with a log link for
positive mortality rates using
[`lme4::glmer`](https://rdrr.io/pkg/lme4/man/glmer.html). Both models
will include region and year as fixed effects and a random intercept for
state. Comparing their model diagnostics and estimated regional and
temporal patterns will form a subproject. A region-by-year interaction
will assess whether regional differences change over time. I will report
relevant contrasts with 95% confidence intervals and discuss model
assumptions, missing data, small-count instability, and unmeasured state
characteristics. The comparisons will describe state-level patterns and
will not establish causal effects.

## References

Bann, David, Shaun Scholes, Rebecca Hardy, and Dara O’Neill. 2021.
“Changes in the Body Mass Index and Blood Pressure Association Across
Time: Evidence from Multiple Cross-Sectional and Cohort Studies.”
*Preventive Medicine* 153: 106825.
<https://doi.org/10.1016/j.ypmed.2021.106825>.

Smart, Rosanna, Terry L. Schell, Andrew R. Morral, and Nancy Nicosia.
2022. “Geographic Disparities in Rising Rates of Firearm-Related
Homicide.” *New England Journal of Medicine* 387 (2): 189–91.
<https://doi.org/10.1056/NEJMc2203322>.
