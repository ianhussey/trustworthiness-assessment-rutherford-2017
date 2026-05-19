### Rationale for Trustworthiness Assessment

I looked into this article on the basis that it is a key citation in Mihilli et al. (2026, [10.1177/07067437261449898](https://doi.org/10.1177/07067437261449898)), which I am considering writing a critique of.



### Research team

Cochrane's INSPECT-SR Trustworthiness Assessment tool (https://inspect.sr/) item 1.3 asks "Do other studies by the research team highlight causes for concern?" 

I note that the first author, Bret Rutherford, has had multiple retractions for research integrity violations and a three year ban from receiving US federal funding. See the [Office of Research Integrity's case summary](https://ori.hhs.gov/content/case-summary-rutherford-bret) and coverage in [The Transmitter](https://www.thetransmitter.org/ethics/former-columbia-university-psychiatrist-committed-research-misconduct-says-federal-watchdog/).



### The central claim of a mediation effect does not reproduce from the reported statistics

INSPECT-SR item 4.9. is "Are there errors in statistical results?"

The article's core claim, in its title, abstract, and discussion, is that "Patient expectancy is a significant mediator of placebo effects in antidepressant trials." (abstract, p.135).

The statistical significance of the mediation tests can be reconstructed from the `a` and `b` paths and their p-values, to recreate the `a*b` path and its p-value. See highlighted results below, which were extracted. 

<img src="/Users/Ian-Hussey/Downloads/mihilli-critique/key claims.png" alt="key claims" style="zoom:50%;" />

I used my {recalc} R package to do this, which checks whether different combinations of analytic choice. For example, whether p values were calculating via z scores (default in MPlus, which the authors state they used on page 138) or using t distributions (and making a range of choices for the assumed N, ranging from the full N to the post dropout N); whether Sobel tests or alternatives were employed; and taking the rounding of the reported estimates into account. 



**HAM-D**

"the HAM-D was defined a priori as the primary clinical outcome measure" (p. 138).

```
# devtools::install_github("ianhussey/recalc")
library(recalc)

# HAM-D outcome
recalc_mediation(a = 0.268, a_digits = 3,
                 p_a = 0.038, p_a_digits = 3,
                 b = -0.279, b_digits = 3,
                 p_b = 0.005, p_b_digits = 3,
                 ab = -0.075, ab_digits = 3,
                 p = 0.046, p_digits = 3,
                 df_t = c(32, 47), # various values of N are possible given dropout/possible imputation; I cover the extremes
                 label = "HAM-D")
```

![recalc_mediation_hamd](/Users/Ian-Hussey/Downloads/mihilli-critique/recalc_mediation_hamd.png)

Results suggest that the standardized `a*b` path recalculates correctly (first row), but its p value does not. The reports `a` and `b` paths and their p values imply an `a*b` mediation path p value (all other rows) of p >= .075 (non-significant), whereas the article reports "p = .046" (significant) (p. 140).



**QIDS-SR**

```
# QIDS-SR outcome
recalc_mediation(a = 0.360, a_digits = 3,
                 p_a = 0.001, p_a_digits = 3, 
                 b = -0.238, b_digits = 3,
                 p_b = 0.036, p_b_digits = 3,
                 ab = -0.086, ab_digits = 3,
                 p = 0.102, p_digits = 3,
                 df_t = c(32, 47), # various values of N are possible given dropout/possible imputation; I cover the extremes
                 label = "QIDS-SR")
```

The article reports "p = .102" (non-significant) (p. 140). Recalculated results are also non-significant, but precise values are not reproduced, i.e., are not compatible with the reported values.



Can the authors comment on the accuracy of the reported mediation analyses?



### Effect size plausibility

INSPECT-SR item 4.7. asks "Are any outcome data, including estimated treatment effects, implausible?" 

#### SMD effect sizes

The article reports only unstandardized (native) values. Using the pooled baseline SD for the HAMD primary outcome measure (reported in Table 1), and the means at the final time point (reported in Figure 3), I approximated estimates of Cohen's d for the two main comparisons.  



**Placebo vs open label SSRI:**

```{r}
pooled_sd <- function(sd, n) {
  sqrt(sum((n - 1) * sd^2) / sum(n - 1))
}

m_intervention <- 10.4 # extracted from figure 3
m_control <- 16.6 # extracted from figure 3
sd_pooled <- pooled_sd(sd = c(5.5, 4.1, 2.8), n = c(26, 20, 4)) # using baseline pooled SD

# SMD/Cohen's d
(m_intervention - m_control)/sd_pooled
```

>  Cohen's d = -1.28



**Placebo-controlled SSRI vs open label SSRI:**

```{r}
m_intervention <- 10.4 # extracted from figure 3
m_control <- 15.1 # extracted from figure 3
sd_pooled <- pooled_sd(sd = c(5.5, 4.1, 2.8), n = c(26, 20, 4)) # using baseline pooled SD

# SMD/Cohen's d
(m_intervention - m_control)/sd_pooled)
```

> Cohen's d = -0.97



In one of the largest and highest quality meta-analyses, Cipriani et al. (2018) reported the average effect of sertraline vs. placebo was Cohen's d = -0.23, 95% CI [-0.44, -0.03], and the average effect of all SSRIs vs. placebo was Cohen's d = -0.30, 95% CI [-0.34, -0.26]. Taking the larger estimate, the current article's results imply an efficacy, in standardized effect size units, for open label SSRI vs. placebo that is 4.6 times larger than average.

More strikingly, the article's results imply that the mere *labeling* of the same SSRI (open label vs placebo labeling) produced an efficacy, in standardized effect size units, that is more than three times as large as the average (actual) placebo vs. SSRI.

Can the authors please comment on the plausibility of these effect sizes?



#### Unstandardized effect sizes

Figure 3 reports the means and their SEs across the conditions and timepoints.

![figure3](/Users/Ian-Hussey/Downloads/mihilli-critique/figure3.png)

The means are identical for the placebo condition visit (time point) 1, 2, 3, and 4.

Can the authors comment on the accuracy and plausibility of these estimates?
