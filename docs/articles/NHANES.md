# BMI and Systolic Blood Pressure in NHANES

## Abstract

A study in England found that higher BMI was associated with higher
systolic blood pressure ([Bann et al. 2021](#ref-BMI2021)). I looked for
a similar pattern among adults aged 40 and older in the 2009–2012 NHANES
data, using one record per participant. After adjustment, a 5 kg/m²
higher BMI was associated with systolic blood pressure that was 0.60 mm
Hg higher on average (95% CI, 0.09 to 1.11 mm Hg). The estimated
association was positive among women and close to zero among men. The
overall association remained positive in the sensitivity analyses.

## Research Question

Among adults aged 40 and older, how is BMI associated with systolic
blood pressure after accounting for age, sex, race, education, smoking
status, and survey cycle?

## Data Provenance

The National Health and Nutrition Examination Survey (NHANES) is a U.S.
survey that collects information through interviews and physical
examinations. I used the [NHANES R
package](https://search.r-project.org/CRAN/refmans/NHANES/html/NHANES.html),
which contains data from the 2009–2010 and 2011–2012 survey cycles. I
kept records for adults aged 40 and older. Because `NHANES` is a
resampled version of `NHANESraw`, some participant IDs appeared more
than once. The repeated records had identical values for the variables
used in this analysis. Since the unit of analysis was the individual
participant, I kept one row per participant ID before evaluating missing
data.

The outcome was average systolic blood pressure (`BPSysAve`), measured
in mm Hg. I divided BMI by 5 so the regression coefficient would
correspond to a five-unit difference in BMI, and I centered age at 50. I
used `Smoke100` to identify never smokers and `SmokeNow` to distinguish
former from current smokers. For never smokers, a missing `SmokeNow`
response reflects a skipped question.

Code

``` r

library(dplyr)
#> 
#> Attaching package: 'dplyr'
#> The following objects are masked from 'package:stats':
#> 
#>     filter, lag
#> The following objects are masked from 'package:base':
#> 
#>     intersect, setdiff, setequal, union

adults <- NHANES::NHANES |> filter(Age >= 40) |> mutate(id = ID, sbp = BPSysAve, bmi = BMI, bmi5 = BMI / 5, age = Age, age50 = Age - 50, sex = factor(Gender), race = factor(Race1), education = factor(Education, ordered = FALSE), cycle = factor(SurveyYr))
         
adults <- adults |> mutate(smoking = case_when(
      Smoke100 == "No" ~ "Never",
      Smoke100 == "Yes" & SmokeNow == "No" ~ "Former",
      Smoke100 == "Yes" & SmokeNow == "Yes" ~ "Current",
      TRUE ~ NA_character_), smoking = factor(smoking, levels = c("Never", "Former", "Current")))

adults <- adults |> select(id, sbp, bmi, bmi5, age, age50, sex, race, education, cycle, smoking) |> distinct(id, .keep_all = TRUE)
```

## Initial Data Structure

Code

``` r

initial_check <- NHANES::NHANES |>
  filter(Age >= 40) |> summarise(
    Records = n(),
    `Unique participants` = n_distinct(ID),
    `Repeated records` = n() - n_distinct(ID))

knitr::kable(initial_check)
```

| Records | Unique participants | Repeated records |
|--------:|--------------------:|-----------------:|
|    4541 |                2879 |             1662 |

Among adults aged 40 and older, the resampled dataset contained 4541
records representing 2879 unique participant IDs.

Code

``` r

duplicate_check <- NHANES::NHANES |> filter(Age >= 40) |>
  distinct(ID, BPSysAve, BMI, Age, Gender, Race1, Education, SurveyYr, Smoke100, SmokeNow) |> count(ID)

table(duplicate_check$n)
#> 
#>    1 
#> 2879
```

The 1662 additional records belonged to repeated IDs, and the variables
used in this analysis were identical within each ID. Therefore, I
retained one row per participant before evaluating missing data.

## Data Cleaning

I counted missing values for each model variable, then kept records with
complete data on all 8 variables. The missing counts can overlap because
one record can be missing more than one variable.

Code

``` r

model_vars <- c("sbp", "bmi5", "age50", "sex", "race", "education", "smoking", "cycle")

model_data <- adults |> select(all_of(model_vars))
missing_n <- colSums(is.na(model_data))

missing_table <- data.frame(Variable = names(missing_n),
  `Missing records` = as.integer(missing_n),
  `Percent missing` = 100 * as.integer(missing_n) / nrow(adults), check.names = FALSE)

knitr::kable(missing_table, digits = 2)
```

| Variable  | Missing records | Percent missing |
|:----------|----------------:|----------------:|
| sbp       |             107 |            3.72 |
| bmi5      |              36 |            1.25 |
| age50     |               0 |            0.00 |
| sex       |               0 |            0.00 |
| race      |               0 |            0.00 |
| education |               7 |            0.24 |
| smoking   |               0 |            0.00 |
| cycle     |               0 |            0.00 |

Code

``` r


adults$included <- complete.cases(model_data)
analysis <- adults |> filter(included) |> droplevels()
```

Of the 2879 eligible records, 2737 had complete data and 142 were
excluded. The complete records represented 2737 unique participant IDs.
To see how the exclusions changed the sample, I compared age, BMI, and
systolic blood pressure between included and excluded records. The BMI
and blood pressure means below use the available values in each group.

Code

``` r

sample_check <- adults |> mutate(Sample = if_else(included, "Included", "Excluded")) |> group_by(Sample) |>
  summarise(Records = n(), `Mean age (years)` = mean(age), `BMI records` = sum(!is.na(bmi)), `Mean BMI (kg/m^2)` = mean(bmi, na.rm = TRUE), `SBP records` = sum(!is.na(sbp)), `Mean SBP (mm Hg)` = mean(sbp, na.rm = TRUE), .groups = "drop")

knitr::kable(sample_check, digits = 2)
```

| Sample | Records | Mean age (years) | BMI records | Mean BMI (kg/m^2) | SBP records | Mean SBP (mm Hg) |
|:---|---:|---:|---:|---:|---:|---:|
| Excluded | 142 | 59.23 | 106 | 28.72 | 35 | 125.63 |
| Included | 2737 | 58.45 | 2737 | 29.20 | 2737 | 125.65 |

A total of 2737 unique participants had complete data and were included
in the regression. The 142 excluded participants were slightly older on
average than those included (59.23 vs 58.45 years). This suggests that
the complete case analysis retained a slightly younger sample.

## Descriptive Results

I summarized age, BMI, and systolic blood pressure for the 2737
participants on all 8 variables used in the regression.

Code

``` r

sample_summary <- analysis |> summarise(Records = n(), `Mean age (years)` = mean(age), `Mean BMI (kg/m²)` = mean(bmi), `SD BMI` = sd(bmi), `Mean SBP (mm Hg)` = mean(sbp), `SD SBP` = sd(sbp))

knitr::kable(sample_summary, digits = 2)
```

| Records | Mean age (years) | Mean BMI (kg/m²) | SD BMI | Mean SBP (mm Hg) | SD SBP |
|--------:|-----------------:|-----------------:|-------:|-----------------:|-------:|
|    2737 |            58.45 |             29.2 |   6.49 |           125.65 |  18.63 |

The mean age was 58.45 years, the mean BMI was 29.2 kg/m², and the mean
systolic blood pressure was 125.65 mm Hg.

### Distributions of BMI and Systolic Blood Pressure (Figure)

Code

``` r

library(ggplot2)
old_par <- par(mfrow = c(1, 2))

hist(analysis$bmi, main = "Distribution of BMI", xlab = "BMI (kg/m²)", ylab = "Number of participants", col = "pink", border = "white")

hist(analysis$sbp, main = "Distribution of Systolic Blood Pressure", xlab = "Systolic blood pressure (mm Hg)", ylab = "Number of participants", col = "pink", border = "white")
```

![](NHANES_files/figure-html/nhanes-bmi-sbp-distributions-1.png)

Code

``` r


par(old_par)
```

BMI was concentrated around the overweight ranges, with a longer upper
tail. Systolic blood pressure also showed a right-skewed distribution,
with a small number of high values.

### Sample Characteristics

Code

``` r

categorical_vars <- c(Sex = "sex", `Race/ethnicity` = "race", Education = "education", `Smoking status` = "smoking", `Survey cycle` = "cycle")

category_summary <- bind_rows(lapply(categorical_vars, function(variable) {
  counts <- table(analysis[[variable]])
  data.frame(Category = names(counts), Participants = as.integer(counts), Percent = 100 * as.integer(counts) / nrow(analysis))
}), .id = "Variable")

knitr::kable(category_summary, digits = 2)
```

| Variable       | Category       | Participants | Percent |
|:---------------|:---------------|-------------:|--------:|
| Sex            | female         |         1404 |   51.30 |
| Sex            | male           |         1333 |   48.70 |
| Race/ethnicity | Black          |          388 |   14.18 |
| Race/ethnicity | Hispanic       |          162 |    5.92 |
| Race/ethnicity | Mexican        |          226 |    8.26 |
| Race/ethnicity | White          |         1759 |   64.27 |
| Race/ethnicity | Other          |          202 |    7.38 |
| Education      | 8th Grade      |          253 |    9.24 |
| Education      | 9 - 11th Grade |          381 |   13.92 |
| Education      | High School    |          597 |   21.81 |
| Education      | Some College   |          754 |   27.55 |
| Education      | College Grad   |          752 |   27.48 |
| Smoking status | Never          |         1432 |   52.32 |
| Smoking status | Former         |          817 |   29.85 |
| Smoking status | Current        |          488 |   17.83 |
| Survey cycle   | 2009_10        |         1464 |   53.49 |
| Survey cycle   | 2011_12        |         1273 |   46.51 |

Among the 2737 participants, women and men made up similar shares of the
sample (51.3% and 48.7%). Nearly two-thirds of participants were White
(64.27%), and over half had never smoked (52.32%).

### BMI and Blood Pressure by Sex (Figure)

Code

``` r

ggplot(analysis, aes(x = bmi, y = sbp, color = sex)) + geom_point(alpha = 0.12) + geom_smooth(method = "lm", formula = y ~ x, se = TRUE) + labs(x = "BMI (kg/m²)", y = "Systolic blood pressure (mm Hg)", color = "Sex") + theme_minimal()
```

![](NHANES_files/figure-html/nhanes-bmi-sbp-by-sex-1.png)

Before adjustment, BMI showed a slight positive association with
systolic blood pressure among women but little association among men.

### Mean Systolic Blood Pressure by Age and Sex (Figure)

Code

``` r

analysis |> mutate(age_group = cut(age, breaks = c(40, 50, 60, 70, Inf), right = FALSE, labels = c("40–49", "50–59", "60–69", "70+"))) |> ggplot(aes(x = age_group, y = sbp, color = sex, group = sex)) +
  stat_summary(fun = mean, geom = "line") +
  stat_summary(fun = mean, geom = "point", size = 2) +
  labs(x = "Age group", y = "Mean systolic blood pressure (mm Hg)", color = "Sex") + theme_minimal()
```

![](NHANES_files/figure-html/nhanes-sbp-by-age-1.png)

Mean systolic blood pressure increased with age in both women and men,
supporting the decision to account for age in the adjusted regression
model.

## Adjusted Association Between BMI and Systolic Blood Pressure

I used a linear regression model to estimate the association between BMI
and systolic blood pressure, adjusting for age, sex, race, education,
smoking status, and survey cycle.

Code

``` r

fit <- lm( sbp ~ bmi5 + age50 + sex + race + education + smoking + cycle, data = analysis)

round(coef(fit)["bmi5"], digits = 2)
#> bmi5 
#>  0.6
round(confint(fit, "bmi5"), digits = 2)
#>      2.5 % 97.5 %
#> bmi5  0.09   1.11
```

### Unadjusted vs. Adjusted Models

Code

``` r

fit_unadjusted <- lm(sbp ~ bmi5, data = analysis)

model_comparison <- data.frame(Model = c("Unadjusted", "Adjusted"), Estimate = c(coef(fit_unadjusted)["bmi5"], coef(fit)["bmi5"]),
  CI_lower = c(confint(fit_unadjusted, "bmi5")[1], confint(fit, "bmi5")[1]),
  CI_upper = c(confint(fit_unadjusted, "bmi5")[2], confint(fit, "bmi5")[2])
)

knitr::kable(model_comparison, digits = 2, col.names = c( "Model", "BMI estimate", "95% CI lower", "95% CI upper"))
```

| Model      | BMI estimate | 95% CI lower | 95% CI upper |
|:-----------|-------------:|-------------:|-------------:|
| Unadjusted |         0.61 |         0.08 |         1.15 |
| Adjusted   |         0.60 |         0.09 |         1.11 |

The unadjusted and adjusted estimates were similar, suggesting that
adjustment for the selected covariates had limited influence on the
estimated BMI association.

### Adjusted Model Results

In the adjusted model, a 5 kg/m² higher BMI was associated with a 0.6 mm
Hg higher systolic blood pressure (95% CI, 0.09 to 1.11 mm Hg). The
association remained positive after adjustment, and the estimated
difference in blood pressure was small on average.

## Does the BMI Association Differ by Sex?

I added a BMI-by-sex interaction to test whether the association between
BMI and systolic blood pressure differed between women and men.

Code

``` r

library(emmeans)
#> Welcome to emmeans.
#> Caution: You lose important information if you filter this package's results.
#> See '? untidy'
fit_sex <- lm(sbp ~ bmi5 * sex + age50 + race + education + smoking + cycle, data = analysis)

sex_slopes <- emtrends(fit_sex, specs = "sex", var = "bmi5")

knitr::kable(as.data.frame(confint(sex_slopes)),digits = 2)
```

| sex    | bmi5.trend |   SE |   df | lower.CL | upper.CL |
|:-------|-----------:|-----:|-----:|---------:|---------:|
| female |       0.98 | 0.32 | 2721 |     0.35 |     1.61 |
| male   |      -0.12 | 0.44 | 2721 |    -0.98 |     0.74 |

### Comparing BMI Slopes by Sex

Code

``` r

summary(pairs(sex_slopes, reverse = TRUE), infer = TRUE)
#>  contrast      estimate   SE   df lower.CL upper.CL t.ratio p.value
#>  male - female     -1.1 0.54 2721    -2.16  -0.0407  -2.036  0.0418
#> 
#> Results are averaged over the levels of: race, education, smoking, cycle 
#> Confidence level used: 0.95
```

After adjustment, a 5 kg/m² higher BMI was associated with 0.98 mm Hg
higher systolic blood pressure among women (95% CI, 0.35, 1.61) and 0.12
mm Hg lower systolic blood pressure among men (95% CI, -0.98, 0.74). The
estimated BMI association was 1.10 mm Hg lower among men than women (95%
CI, −2.16 to −0.04 mm Hg), suggesting that the association may differ by
sex (p = 0.042).

### Adjusted BMI Associations by Sex (Figure)

Code

``` r

sex_ci <- as.data.frame(confint(sex_slopes))
overall_ci <- confint(fit, "bmi5")

plot_data <- data.frame(Group = c("Overall", "Women", "Men"),
  Estimate = c(coef(fit)["bmi5"], sex_ci$bmi5.trend),
  Lower = c(overall_ci[1], sex_ci$lower.CL),
  Upper = c(overall_ci[2], sex_ci$upper.CL))

ggplot(plot_data, aes(x = Group, y = Estimate)) +
  geom_pointrange(aes(ymin = Lower, ymax = Upper)) +
  geom_hline(yintercept = 0, linetype = "dashed") +
  labs(x = NULL, y = "SBP difference (mm Hg)") + theme_minimal()
```

![](NHANES_files/figure-html/nhanes-adjusted-bmi-associations-1.png)

The estimated BMI association was positive in the overall sample and
among women. Among men, the estimate was close to zero, and the 95%
confidence interval included zero. The interaction analysis suggested
that the association may differ by sex.

## Model Checks and Sensitivity Analyses

After estimating the BMI–blood pressure association, I checked the main
model using a residual-versus-fitted plot and a normal Q–Q plot.

Code

``` r

old_par <- par(mfrow = c(1, 2))
plot(fit, which = c(1, 2), pch = 16, cex = 0.4)
```

![](NHANES_files/figure-html/nhanes-model-diagnostics-1.png)

Code

``` r

par(old_par)
```

The residuals were mostly centered around zero. The upper tail of the
Q–Q plot rose above the reference line, suggesting that some positive
residuals were larger than expected under normality.

### Checking Linearity

Code

``` r

fit_age2 <- update(fit, . ~ . + I(age50^2))
anova(fit, fit_age2)
#> Analysis of Variance Table
#> 
#> Model 1: sbp ~ bmi5 + age50 + sex + race + education + smoking + cycle
#> Model 2: sbp ~ bmi5 + age50 + sex + race + education + smoking + cycle + 
#>     I(age50^2)
#>   Res.Df    RSS Df Sum of Sq      F  Pr(>F)  
#> 1   2722 811839                              
#> 2   2721 810553  1    1286.4 4.3185 0.03779 *
#> ---
#> Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

fit_bmi2 <- update(fit, . ~ . + I(bmi5^2))
anova(fit, fit_bmi2)
#> Analysis of Variance Table
#> 
#> Model 1: sbp ~ bmi5 + age50 + sex + race + education + smoking + cycle
#> Model 2: sbp ~ bmi5 + age50 + sex + race + education + smoking + cycle + 
#>     I(bmi5^2)
#>   Res.Df    RSS Df Sum of Sq      F  Pr(>F)  
#> 1   2722 811839                              
#> 2   2721 810990  1    849.59 2.8505 0.09146 .
#> ---
#> Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

round(coef(fit_age2)["bmi5"], 2)
#> bmi5 
#> 0.65
round(confint(fit_age2, "bmi5"), 2)
#>      2.5 % 97.5 %
#> bmi5  0.14   1.17
```

Adding a quadratic age term improved model fit, but the estimated BMI
association changed only from 0.60 to 0.65 mm Hg. Adding a quadratic BMI
term provided weaker evidence of improved model fit.

### Cook’s Distance

I used Cook’s distance to identify the most influential participant and
refit the model after removing that participant.

Code

``` r

most_influential <- which.max(cooks.distance(fit))
check_id <- analysis$id[most_influential]

check_data <- analysis |> filter(id != check_id)

fit_check <- update(fit, data = check_data)

round(c(Full_sample = coef(fit)[["bmi5"]], Without_that_ID = coef(fit_check)[["bmi5"]]), digits = 2)
#>     Full_sample Without_that_ID 
#>            0.60            0.59
```

The estimated systolic blood pressure difference per 5 kg/m² higher BMI
changed from 0.6 to 0.59 mm Hg. The estimated association remained
positive and nearly the same in size.

### Robust Regression

Code

``` r

fit_robust <- MASS::rlm(formula(fit), data = analysis)

fit_sex_robust <- MASS::rlm(formula(fit_sex), data = analysis)

robust_comparison <- data.frame(Model = c("Ordinary least squares", "Robust regression"), Overall = c(coef(fit)["bmi5"], coef(fit_robust)["bmi5"]),
  Women = c(coef(fit_sex)["bmi5"], coef(fit_sex_robust)["bmi5"]),
  Men = c(coef(fit_sex)["bmi5"]+ coef(fit_sex)["bmi5:sexmale"], coef(fit_sex_robust)["bmi5"] +
coef(fit_sex_robust)["bmi5:sexmale"]))

knitr::kable(robust_comparison, digits = 2)
```

| Model                  | Overall | Women |   Men |
|:-----------------------|--------:|------:|------:|
| Ordinary least squares |     0.6 |  0.98 | -0.12 |
| Robust regression      |     0.7 |  1.03 |  0.09 |

I also fitted robust regression models to examine sensitivity to
observations with large residuals. The overall BMI association remained
positive, and the estimated association remained larger among women than
men.

## Limitations

Participants excluded because of missing data were slightly older on
average than those included. Keeping one row per participant changed the
weighting built into the resampled NHANES data, so I interpret the
unweighted regression results as associations within this sample. The
data are cross-sectional, and factors such as blood pressure medication
use could affect the observed association.

## Conclusions

Among adults aged 40 and older in this NHANES sample, a 5 kg/m² higher
BMI was associated with systolic blood pressure that was 0.60 mm Hg
higher on average after adjustment (95% CI, 0.09 to 1.11 mm Hg). The
overall association remained positive after adding a quadratic age term
and using robust regression. The estimated association was positive
among women and close to zero among men, suggesting that the association
may differ by sex.

## References

Bann, David, Shaun Scholes, Rebecca Hardy, and Dara O’Neill. 2021.
“Changes in the Body Mass Index and Blood Pressure Association Across
Time: Evidence from Multiple Cross-Sectional and Cohort Studies.”
*Preventive Medicine* 153: 106825.
<https://doi.org/10.1016/j.ypmed.2021.106825>.

## AI Use Disclosure

1.  What’s a reasonable way to handle missing data in my NHANES analysis
    of BMI and systolic blood pressure?

2.  What R code can I use to classify NHANES participants as never,
    former, or current smokers based on Smoke100 and SmokeNow?

3.  How can I keep one row per participant ID and refit the regression
    in R?

4.  What should I focus on in the Descriptive Results section to help
    readers understand my NHANES sample before adjustment?

5.  How can I create a simple ggplot in R showing mean systolic blood
    pressure across age groups separately for women and men?

6.  How can I estimate the BMI 95% effect separately for women and men
    in R?

7.  Do I need to check the linearity assumption for age and BMI using
    quadratic terms and ANOVA in R?

8.  How can I use robust regression to check whether the estimated BMI
    associations are sensitive to observations with large residuals?
