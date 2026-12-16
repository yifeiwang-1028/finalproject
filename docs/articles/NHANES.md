# BMI and Systolic Blood Pressure in NHANES

## Research question

Among adults aged 40 and older, how is BMI associated with systolic
blood pressure after accounting for age, sex, race, education, smoking
status, and survey cycle?

### NHANES 2009-2012 data

The National Health and Nutrition Examination Survey (NHANES) is a U.S.
survey that collects information through interviews and physical
examinations. BMI is calculated from measured height and weight, and
systolic blood pressure is measured during the exam. The dataset also
includes information on age, sex, race and ethnicity, education, and
smoking history.

## Data source and cleaning

I used the [NHANES R
package](https://search.r-project.org/CRAN/refmans/NHANES/html/NHANES.html),
which contains data from the 2009–2010 and 2011–2012 survey cycles. I
kept records for adults aged 40 and older. Some participants appeared
more than once because the package dataset was created by resampling. I
kept one row per participant ID before checking for missing data.

The outcome was average systolic blood pressure (`BPSysAve`), measured
in mm Hg. I divided BMI by 5 so the regression coefficient would
correspond to a five-unit difference in BMI, and I centered age at 50. I
used `Smoke100` to identify never smokers and `SmokeNow` to distinguish
former from current smokers. Their missing `SmokeNow` response reflects
a skipped question.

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

Of the 2879 unique participants, 2737 had complete data and were
included in the regression. The 142 excluded participants were slightly
older on average than those included (59.23 vs 58.45 years). This
suggests that the complete case analysis retained a slightly younger
sample.

## Descriptive Results

I summarized age, BMI, and systolic blood pressure for the 2737
participants with complete data on all 8 variables used in the
regression. I then plotted systolic blood pressure vs BMI to see what
the relationship looked like before adjusting for the other variables.

Code

``` r

library(ggplot2)

sample_summary <- analysis |> summarise(Records = n(), `Mean age (years)` = mean(age), `Mean BMI (kg/m²)` = mean(bmi), `SD BMI` = sd(bmi), `Mean SBP (mm Hg)` = mean(sbp), `SD SBP` = sd(sbp))

knitr::kable(sample_summary, digits = 2)
```

| Records | Mean age (years) | Mean BMI (kg/m²) | SD BMI | Mean SBP (mm Hg) | SD SBP |
|--------:|-----------------:|-----------------:|-------:|-----------------:|-------:|
|    2737 |            58.45 |             29.2 |   6.49 |           125.65 |  18.63 |

The mean age was 58.45 years, the mean BMI was 29.2 kg/m², and the mean
systolic blood pressure was 125.65 mm Hg.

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

Code

``` r

ggplot(analysis, aes(x = bmi, y = sbp)) +
  geom_point(alpha = 0.15) +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE) +
  labs(x = "BMI (kg/m²)", y = "Systolic blood pressure (mm Hg)")
```

![](NHANES_files/figure-html/unnamed-chunk-7-1.png)

I then plotted systolic blood pressure against BMI to see how the two
measures were related before adjusting for other variables. Each point
represents one participant, the fitted line slopes slightly upward, and
blood pressure varies widely among people with similar BMI values.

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

In the adjusted model, a 5 kg/m² higher BMI was associated with a 0.6 mm
Hg higher systolic blood pressure (95% CI, 0.09 to 1.11 mm Hg). The
association remained positive after adjustment, and the estimated
difference in blood pressure was small on average.

## Does the BMI Association Differ by Sex?

I added a BMI-by-sex interaction to test whether the association between
BMI and systolic blood pressure differed between women and men.

Code

``` r

fit_sex <- lm(sbp ~ bmi5 * sex + age50 + race + education + smoking + cycle, data = analysis)

b <- coef(fit_sex)
women <- b["bmi5"]
men <- women + b["bmi5:sexmale"]

round(c(Women = unname(women), Men = unname(men)), digits = 2)
#> Women   Men 
#>  0.98 -0.12
round(confint(fit_sex, "bmi5:sexmale"), digits = 2)
#>              2.5 % 97.5 %
#> bmi5:sexmale -2.16  -0.04
```

After adjustment, a 5 kg/m² higher BMI was associated with 0.98 mm Hg
higher systolic blood pressure among women and a 0.12 mm Hg lower
systolic blood pressure among men. The estimated association was 0.98 +
0.12 = 1.1 mm Hg lower among men than women (95% CI for the male-female
difference, -2.16 to -0.04 mm Hg).

Looking at women and men separately showed a positive association among
women and an estimate close to zero among men.

## Model Checks and Limitations

After estimating the BMI–blood pressure association, I checked the main
model using a residual-versus-fitted plot and a normal Q–Q plot.

Code

``` r

old_par <- par(mfrow = c(1, 2))
plot(fit, which = c(1, 2), pch = 16, cex = 0.4)
```

![](NHANES_files/figure-html/unnamed-chunk-10-1.png)

Code

``` r

par(old_par)
```

The residuals were mostly centered around zero. The upper tail of the
Q–Q plot rose above the reference line, suggesting that some positive
residuals were larger than expected under normality.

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

### Limitations

Participants excluded because of missing data were slightly older on
average than those included. Keeping one row per participant changed the
weighting built into the resampled NHANES data, so I interpret the
unweighted regression results as associations within this sample. The
data are cross-sectional, and factors such as blood pressure medication
use could affect the observed association.

### Conclusions

Among adults aged 40 and older in this NHANES sample, a 5 kg/m² higher
BMI was associated with systolic blood pressure that was 0.60 mm Hg
higher on average after adjustment (95% CI, 0.09 to 1.11 mm Hg). The
estimated association was positive among women and close to zero among
men. The differences observed between women and men also suggest that it
would be useful to report results separately by sex when evaluating
hypertension prevention programs.

## References

Bann, David, Shaun Scholes, Rebecca Hardy, and Dara O’Neill. 2021.
“Changes in the Body Mass Index and Blood Pressure Association Across
Time: Evidence from Multiple Cross-Sectional and Cohort Studies.”
*Preventive Medicine* 153: 106825.
<https://doi.org/10.1016/j.ypmed.2021.106825>.

### AI use disclosure

1.  What’s a reasonable way to handle missing data in my NHANES analysis
    of BMI and systolic blood pressure?

2.  What R code can I use to classify NHANES participants as never,
    former, or current smokers based on Smoke100 and SmokeNow?

3.  How can I keep one row per participant ID and refit the regression
    in R?

4.  What should I focus on in the Descriptive Results section to help
    readers understand my NHANES sample before adjustment?
