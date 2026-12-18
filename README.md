# BST 260 Final Project

I used two public health datasets to study the association between body mass index (BMI) and systolic blood pressure, and changes in homicide mortality across U.S. regions. Both analyses use R for data cleaning, visualization, regression modeling, and model checks.

## BMI and systolic blood pressure

Do adults with higher BMI tend to have higher systolic blood pressure? I analyzed 2,737 unique adults aged 40 and older with complete data from the 2009–2012 National Health and Nutrition Examination Survey (NHANES).

- A 5 kg/m² higher BMI was associated with 0.60 mm Hg higher systolic blood pressure after adjustment (95% CI, 0.09 to 1.11 mm Hg).
- The estimated association was positive among women and close to zero among men, suggesting that the association may differ by sex.
- The overall association remained positive after adding a quadratic age term and using robust regression.

[Read the full BMI and blood pressure analysis](https://yifeiwang-1028.github.io/finalproject/articles/NHANES.html)

![Adjusted BMI associations in the overall sample and by sex, with 95% confidence intervals](https://yifeiwang-1028.github.io/finalproject/articles/NHANES_files/figure-html/unnamed-chunk-16-1.png)<br>
*Estimated difference in systolic blood pressure per 5 kg/m² higher BMI, with 95% confidence intervals.*

## Homicide death rates across U.S. regions

How did homicide death rates differ across U.S. regions, and did these differences change over time? I compared age-adjusted state homicide mortality rates from the CDC across the four U.S. Census regions from 2014 to 2024.

- The South had the highest average state homicide rate in every year. The average fell after 2021 and remained the highest in 2024.
- The estimated South-to-Northeast rate ratio rose from 2.34 in 2014 to 3.02 in 2024.
- The log-rate and Gamma mixed-effects models gave similar estimates of regional differences.

[Read the full homicide mortality analysis](https://yifeiwang-1028.github.io/finalproject/articles/cdcmurd.html)

![Line chart of mean state homicide death rates by U.S. Census region from 2014 to 2024](https://yifeiwang-1028.github.io/finalproject/articles/cdcmurd_files/figure-html/unnamed-chunk-8-1.png)<br>
*Each line shows the average of available state rates in one region, giving each state equal weight.*

[Project proposal](https://yifeiwang-1028.github.io/finalproject/articles/proposal.html)
