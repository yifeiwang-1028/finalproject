# How Homicide Death Rates Changed Across U.S. Regions, 2014–2024

## Abstract

A previous study found that firearm homicide trends varied across U.S.
states from 2014 to 2019 ([Smart et al. 2022](#ref-Death2022)). That
made me wonder whether similar geographic differences would show up for
all homicides and how the gaps between regions changed over time. I used
CDC data to examine how age-adjusted mortality from all homicides
differed across the four U.S. Census regions from 2014 to 2024. The
South had the highest average state rate in every year. The estimated
South-to-Northeast rate ratio rose from 2.34 in 2014 to 3.02 in 2024.
The log-rate and Gamma models gave similar overall estimates of regional
differences.

## Research Question

How did age-adjusted homicide mortality rates differ across the four
U.S. Census regions, and how did those differences change from 2014
through 2024?

## Data Provenance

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
data(cdcmurd, package = "finalproject")
help("cdcmurd", package = "finalproject")
```

I used the `cdcmurd` dataset from the `finalproject` R package. The data
originally came from the [CDC/NCHS Homicide Mortality
page](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html).

The CDC classifies a death as a homicide based on the underlying cause
recorded on the death certificate (ICD-10 codes `*U01–*U02`, X85–Y09,
Y87.1)([National Center for Health Statistics
2026](#ref-CDCCauseOfDeath)). It calculates age-adjusted rates by
applying the age distribution of the 2000 U.S. standard population to
age-specific death rates. Using the same age weights makes the rates
easier to compare across states and years. The 20 death cutoff comes
from the CDC WONDER guidance, which flagged rates based on fewer than 20
deaths as unreliable([Centers for Disease Control and Prevention,
n.d.](#ref-CDCWonderMCD)).

## Data Cleaning

I kept the consecutive years 2014–2024 and matched state abbreviations
to Census regions using R’s state.region. The outcome was the
age-adjusted homicide mortality rate per 100,000 people. I kept
Washington, D.C., separate from the regional analysis.

I kept state-years with a positive rate and at least 20 reported
deaths(CDC WONDER cutoff).

Code

``` r

library(knitr)

state_regions <- data.frame(state = state.abb, region = factor(state.region, levels = c("Northeast", "North Central", "South", "West"), labels = c("Northeast", "Midwest", "South", "West")))

cdc <- cdcmurd |> filter(YEAR %in% 2014:2024) |> select(year = YEAR, state = Location, rate = Death.Rate, deaths = Deaths)

state_year_counts <- table(cdc$state, cdc$year)
stopifnot(all(state_year_counts <= 1))

dc <- cdc |> filter(state == "District of Columbia")

states <- cdc |> filter(state != "District of Columbia") |>
  left_join(state_regions, by = "state") |>
  mutate(usable = !is.na(rate) & rate > 0 & !is.na(deaths) & deaths >= 20)

stopifnot(!any(is.na(states$region)))

excluded <- states |> filter(!usable) |> select(year, state, region, deaths, rate) |> arrange(year, state)

kable(excluded)
```

| year | state | region    | deaths | rate |
|-----:|:------|:----------|-------:|-----:|
| 2014 | ND    | Midwest   |     15 |   NA |
| 2014 | NH    | Northeast |     17 |   NA |
| 2014 | VT    | Northeast |     16 |   NA |
| 2015 | NH    | Northeast |     18 |   NA |
| 2015 | VT    | Northeast |     16 |   NA |
| 2015 | WY    | West      |     17 |  0.0 |
| 2016 | ME    | Northeast |     19 |   NA |
| 2016 | ND    | Midwest   |     17 |   NA |
| 2016 | NH    | Northeast |     18 |   NA |
| 2016 | VT    | Northeast |     11 |   NA |
| 2016 | WY    | West      |     17 |   NA |
| 2017 | ME    | Northeast |     19 |   NA |
| 2017 | ND    | Midwest   |     15 |   NA |
| 2017 | NH    | Northeast |     17 |   NA |
| 2017 | RI    | Northeast |     19 |   NA |
| 2017 | VT    | Northeast |     15 |   NA |
| 2017 | WY    | West      |     19 |   NA |
| 2018 | ME    | Northeast |     19 |   NA |
| 2018 | RI    | Northeast |     16 |  0.0 |
| 2018 | VT    | Northeast |     14 |   NA |
| 2019 | VT    | Northeast |     11 |   NA |
| 2020 | NH    | Northeast |     14 |  0.0 |
| 2020 | VT    | Northeast |     14 |   NA |
| 2021 | NH    | Northeast |     15 |  0.0 |
| 2021 | VT    | Northeast |     10 |   NA |
| 2021 | WY    | West      |     16 |   NA |
| 2022 | VT    | Northeast |     18 |   NA |
| 2022 | WY    | West      |     17 |   NA |
| 2023 | WY    | West      |     18 |   NA |
| 2024 | NH    | Northeast |     18 |  1.4 |

Code

``` r

zero_rates <- states |> filter(rate == 0, deaths > 0) |>
  select(state, year, rate, deaths) |> arrange(year, state)

knitr::kable(zero_rates)
```

| state | year | rate | deaths |
|:------|-----:|-----:|-------:|
| WY    | 2015 |    0 |     17 |
| RI    | 2018 |    0 |     16 |
| NH    | 2020 |    0 |     14 |
| NH    | 2021 |    0 |     15 |

Four records had a rate of zero despite reporting homicide deaths. All
four were excluded from the analysis.

Code

``` r

cdc_analysis <- states |> filter(usable) |> mutate(year_factor = factor(year))

nrow(states)        
#> [1] 550
nrow(excluded)      
#> [1] 30
nrow(cdc_analysis)
#> [1] 520
```

After screening, 520 of the 550 state-year records remained.

## Descriptive Results

Code

``` r

regional_trends <- cdc_analysis |> group_by(region, year) |> summarise(states_included = n(), mean_rate = mean(rate), .groups = "drop")

regional_trends |> filter(year %in% c(2014, 2021, 2024)) |>
  knitr::kable(digits = 2)
```

| region    | year | states_included | mean_rate |
|:----------|-----:|----------------:|----------:|
| Northeast | 2014 |               7 |      3.20 |
| Northeast | 2021 |               7 |      4.46 |
| Northeast | 2024 |               8 |      3.12 |
| Midwest   | 2014 |              11 |      4.40 |
| Midwest   | 2021 |              12 |      7.08 |
| Midwest   | 2024 |              12 |      5.59 |
| South     | 2014 |              16 |      6.95 |
| South     | 2021 |              16 |     11.94 |
| South     | 2024 |              16 |      9.16 |
| West      | 2014 |              13 |      3.85 |
| West      | 2021 |              12 |      6.03 |
| West      | 2024 |              13 |      5.27 |

I averaged the available state rates within each region and year, giving
each state equal weight. The South had the highest average state rate in
every year. Its average rose from 6.95 deaths per 100000 in 2014 to
11.94 in 2021, then fell to 9.16 in 2024.

### Homicide Rates in Washington, D.C. (Table)

Code

``` r

dc |> filter(year %in% c(2014, 2021, 2024)) |> arrange(year) |> select(Year = year, `Deaths per 100,000` = rate) |> kable(digits = 2)
```

| Year | Deaths per 100,000 |
|-----:|-------------------:|
| 2014 |               13.7 |
| 2021 |               30.0 |
| 2024 |               23.3 |

In Washington, D.C., the age-adjusted homicide mortality rate increased
from 13.7 per 100000 in 2014 to 30 in 2021, and 23.3 in 2024.

### Regional Homicide Trends (Figure)

Code

``` r

library(ggplot2)
ggplot(regional_trends, aes(x = year, y = mean_rate, color = region)) + geom_line() + geom_point() +
  labs(x = "Year", y = "Mean state homicide rate per 100000", color = "Census region")
```

![](cdcmurd_files/figure-html/unnamed-chunk-8-1.png)

### Homicide Rate Distributions by Region (Figure)

Code

``` r

cdc_analysis |> filter(year %in% c(2014, 2021, 2024)) |> ggplot(aes(x = region, y = rate)) + geom_boxplot() + facet_wrap(~year) + coord_flip() + labs(x = NULL, y = "Deaths per 100,000") + theme_minimal()
```

![](cdcmurd_files/figure-html/cdc-regional-distributions-1.png)

The South had the highest median state homicide rate in all three
selected years. The median increased from 2014 to 2021 and then declined
in 2024.

### State-Level Homicide Trends (Figure)

Code

``` r

states |> mutate(plot_rate = if_else(usable, rate, NA_real_)) |> ggplot(aes(x = year, y = plot_rate, group = state)) + geom_line(alpha = 0.5, na.rm = TRUE) + geom_point(size = 0.7, alpha = 0.5, na.rm = TRUE) + facet_wrap(~region) + labs(x = "Year", y = "Deaths per 100,000") + theme_minimal()
```

![](cdcmurd_files/figure-html/cdc-state-trends-1.png)

Homicide rates varied across states, especially in the South. Rates
increased in many states around 2020–2021 and declined afterward.

## Regional Differences in Homicide Mortality After Accounting for Year

I wanted to see how homicide mortality rates differed across regions
after accounting for year-to-year changes. Since each state contributed
data for multiple years, I used a mixed-effects model that allowed each
state to have its own baseline rate. I modeled the log of the mortality
rate and used the Northeast as the reference region. I report the
comparisons as rate ratios.

Code

``` r

library(nlme)
#> 
#> Attaching package: 'nlme'
#> The following object is masked from 'package:dplyr':
#> 
#>     collapse

fit_cdc <- lme(log(rate) ~ region + year_factor,
  random = ~ 1 | state, data = cdc_analysis)

fixed_ci <- intervals(fit_cdc, which = "fixed")$fixed
region_rows <- c("regionMidwest", "regionSouth", "regionWest")

rate_ratios <- exp(fixed_ci[region_rows, ])
kable(rate_ratios, digits = 2)
```

|               | lower | est. | upper |
|:--------------|------:|-----:|------:|
| regionMidwest |  1.16 | 1.67 |  2.41 |
| regionSouth   |  1.99 | 2.82 |  3.98 |
| regionWest    |  1.04 | 1.49 |  2.13 |

After accounting for calendar year, the estimated homicide mortality
rate in the South was 2.82 times the rate in the Northeast (95% CI, 1.99
to 3.98).

## Did Regional Differences Change Over Time?

I added a region-by-year interaction to see whether the differences
between regions changed over time.

Code

``` r

fit_cdc_ml <- lme(log(rate) ~ region + year_factor, random = ~ 1 | state, data = cdc_analysis, method = "ML")

fit_cdc_interaction <- lme(log(rate) ~ region * year_factor, random = ~ 1 | state, data = cdc_analysis, method = "ML")

anova(fit_cdc_ml, fit_cdc_interaction)
#>                     Model df       AIC       BIC   logLik   Test  L.Ratio
#> fit_cdc_ml              1 16 -385.8075 -317.7463 208.9038                
#> fit_cdc_interaction     2 46 -376.5607 -180.8846 234.2803 1 vs 2 50.75316
#>                     p-value
#> fit_cdc_ml                 
#> fit_cdc_interaction  0.0103
```

The likelihood-ratio test provided evidence that regional differences in
homicide mortality varied across years (χ² = 50.75316, p = 0.0103).

## How Did the South–Northeast Gap Change?

The interaction test suggested that regional differences changed over
time. I focused on the South because it had the highest average state
homicide rate in every year, and I compared it with the Northeast, the
model’s reference region. I estimated the South-to-Northeast rate ratio
in 2014, 2021, and 2024.

Code

``` r

years <- c("2014", "2021", "2024")

south_by_year <- bind_rows(lapply(years, function(y) {
  year_data <- cdc_analysis |>
  mutate(year_factor = relevel(year_factor, ref = y))

  year_fit <- update(fit_cdc_interaction, data = year_data)
  ci <- intervals(year_fit, which = "fixed")$fixed

  c(Year = as.integer(y), exp(ci["regionSouth", c("est.", "lower", "upper")]))
}))

kable(south_by_year, digits = 2, col.names = c("Year", "Rate ratio", "95% CI lower", "95% CI upper"))
```

| Year | Rate ratio | 95% CI lower | 95% CI upper |
|-----:|-----------:|-------------:|-------------:|
| 2014 |       2.34 |         1.65 |         3.32 |
| 2021 |       3.01 |         2.12 |         4.26 |
| 2024 |       3.02 |         2.14 |         4.27 |

The estimated homicide mortality rate in the South was 2.34 times the
Northeast rate in 2014, compared with 3.01 times in 2021 and 3.02 times
in 2024. The model estimated a wider relative gap in 2024 than in 2014.

### South-to-Northeast Rate Ratios (Figure)

Code

``` r

ggplot(south_by_year, aes(x = factor(Year), y = est.)) + geom_pointrange(aes(ymin = lower, ymax = upper)) + geom_hline(yintercept = 1, linetype = "dashed") + labs(x = "Year", y = "South-to-Northeast rate ratio") + theme_minimal()
```

![](cdcmurd_files/figure-html/cdc-south-northeast-ratio-1.png)

The estimated South-to-Northeast rate ratio was higher in 2021 and 2024
than in 2014. All three confidence intervals were above 1.

## Comparing the Log-Rate and Gamma Models

I also fit a Gamma mixed-effects model to see whether the estimated
regional differences were similar under a different model for the
mortality rates. I used the same observations and predictors as in the
log-rate model.

Code

``` r

library(lme4)
#> Loading required package: Matrix
#> 
#> Attaching package: 'lme4'
#> The following object is masked from 'package:nlme':
#> 
#>     lmList
fit_gamma <- glmer(rate ~ region + year_factor + (1 | state), family = Gamma(link = "log"), data = cdc_analysis, nAGQ = 9, control = glmerControl(optimizer = "bobyqa"))

region_rows <- c("regionMidwest", "regionSouth", "regionWest")

model_comparison <- data.frame( Region = c("Midwest", "South", "West"), Log_rate_model = exp(fixef(fit_cdc)[region_rows]), Gamma_model = exp(fixef(fit_gamma)[region_rows]), row.names = NULL)

kable(model_comparison, digits = 2)
```

| Region  | Log_rate_model | Gamma_model |
|:--------|---------------:|------------:|
| Midwest |           1.67 |        1.66 |
| South   |           2.82 |        2.79 |
| West    |           1.49 |        1.48 |

Both models estimated the largest regional difference between the South
and Northeast. The estimated rate ratio was 2.82 in the log-rate model
and 2.79 in the Gamma model.

## Model Diagnostics

The two models gave similar estimates of regional differences. I then
checked the residuals to see how well each model fit the state-year
data. I plotted residuals against fitted values for both models to check
for systematic patterns. I also used a normal Q–Q plot to check the
residual distribution of the log-rate model.

Code

``` r

log_fitted <- exp(fitted(fit_cdc))
log_resid <- residuals(fit_cdc, type = "pearson")

gamma_fitted <- fitted(fit_gamma)
gamma_resid <- residuals(fit_gamma, type = "pearson", scaled = TRUE)

y_limits <- range(log_resid, gamma_resid)
old_par <- par(mfrow = c(1, 3))

plot(log_fitted, log_resid, main = "Log-rate model", xlab = "Fitted rate per 100,000", ylab = "Pearson residual", ylim = y_limits, pch = 16, cex = 0.6)
abline(h = 0, lty = 2)

plot(gamma_fitted, gamma_resid, main = "Gamma model", xlab = "Fitted rate per 100,000", ylab = "Pearson residual", ylim = y_limits, pch = 16, cex = 0.6)
abline(h = 0, lty = 2)

qqnorm(log_resid, main = "Normal Q–Q: log-rate model")
qqline(log_resid)
```

![](cdcmurd_files/figure-html/cdc-model-diagnostics-1.png)

Code

``` r


par(old_par)
```

For both models, residuals were mostly centered around zero and appeared
more spread out at lower fitted rates. The log-rate model’s Q–Q plot
followed the reference line in the middle and departed from it at both
ends, suggesting more extreme residuals than expected under normality.

## State Homicide Mortality in 2024 (Map)

I used an interactive map to show where homicide mortality rates were
higher or lower in 2024, the most recent year in the dataset.

Code

``` r

library(leaflet)

state_points <- data.frame(state = state.abb, lon = state.center$x, lat = state.center$y)
state_points[state_points$state == "AK", c("lon", "lat")] <- c(-152.84, 63.35)
state_points[state_points$state == "HI", c("lon", "lat")] <- c(-155.50, 19.83)

map_2024 <- states |> filter(year == 2024) |>
  left_join(state_points, by = "state") |>
  mutate(map_rate = if_else(usable, rate, NA_real_))

pal <- colorNumeric("YlOrRd", map_2024$map_rate, na.color = "pink")

leaflet(map_2024) |> addTiles() |> fitBounds(-160, 18, -66, 65) |> addCircleMarkers(lng = ~lon, lat = ~lat, fillColor = ~pal(map_rate), radius = 6, fillOpacity = 0.9, stroke = FALSE, label = ~state) |> addLegend(pal = pal, values = ~map_rate, title = "Deaths per 100,000", na.label = "Rate excluded")
```

Each dot shows a state’s age-adjusted homicide mortality rate in 2024.
Darker colors indicate more deaths per 100000 people. New Hampshire is
shown in pink because it reported 18 deaths, below the 20 death cutoff
used in this analysis.

## Limitations

I excluded 30 of the 550 state-year records because their rates were
missing or did not meet the screening criteria. Of the 30 excluded
state-year records, 21 were from the Northeast. The resulting
differences in state coverage across regions and years may affect
comparisons. Factors outside the model, such as how urban or rural a
state is, may also help explain some of the differences. Residuals from
the same state may also be correlated over time.

## Conclusions

From 2014 to 2024, the South had the highest average state homicide
mortality rate among the four Census regions in every year. The
estimated South-to-Northeast rate ratio rose from 2.34 in 2014 to 3.02
in 2024. The log-rate and Gamma models also gave similar overall
estimates of the South-to-Northeast difference after accounting for
year. The South’s consistently higher homicide death rates suggest that
the region warrants particular attention. Local data can help identify
where additional prevention resources are most needed and guide efforts
tailored to each community.

## References

Centers for Disease Control and Prevention. n.d. “Multiple Cause of
Death, 1999–2020.” CDC WONDER. Accessed December 17, 2026.
<https://wonder.cdc.gov/wonder/help/mcd.html>.

National Center for Health Statistics. 2026. “Cause of Death.” Health,
United States, September 16.
<https://www.cdc.gov/nchs/hus/sources-definitions/cause-of-death.htm>.

Smart, Rosanna, Terry L. Schell, Andrew R. Morral, and Nancy Nicosia.
2022. “Geographic Disparities in Rising Rates of Firearm-Related
Homicide.” *New England Journal of Medicine* 387 (2): 189–91.
<https://doi.org/10.1056/NEJMc2203322>.

## AI Use Disclosure

1.  I used ChatGPT 6.2sol to help find the CDC’s homicide definition and
    draft this description.

2.  How do I exclude D.C. and match the remaining states to their Census
    regions in R?

3.  What descriptive statistics and plots would best show how
    age-adjusted homicide rates vary across Census regions and time?

4.  How can I use a random intercept to give each state its own baseline
    homicide rate in a mixed-effects model in R?

5.  How can I use my region-by-year interaction model in R to estimate
    South-to-Northeast homicide rate ratios and 95% confidence intervals
    for 2014, 2021, and 2024?

6.  How does glmer works for Gamma?

7.  How can I make my model diagnostic plots easier to compare in
    R?(residuals-fitted plots, Q–Q plot)

8.  What longitude and latitude should I use for Alaska and Hawaii on my
    Leaflet map?

9.  How can I make my Leaflet map easier to read and more visually?

10. How can I use ggplot2 to visualize homicide mortality trends for
    individual states, with separate panels for each Census region?
