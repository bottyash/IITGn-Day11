================================================================================
  Assignment — Week 04 · Day 19
  PG Diploma · AI-ML & Agentic AI Engineering · IIT Gandhinagar
  Deadline: Day 20 · 09:15 AM
================================================================================

REPOSITORY CONTENTS
-------------------

  W4_D19_AM_PythonStats.ipynb     AM session notebook
  W4_D19_PM_Distributions.ipynb  PM session notebook
  README.txt                      this file

Both notebooks are self-contained Colab files. Open either one, click
"Runtime > Run all", and every cell executes from top to bottom with no
extra setup — the first cell installs all dependencies via pip.


--------------------------------------------------------------------------------
AM SESSION  —  W4_D19_AM_PythonStats.ipynb
Topics: Python Fundamentals (Loops, Higher-Order Functions, List
        Comprehension), Descriptive Statistics, Hypothesis Testing
--------------------------------------------------------------------------------

PART A — Concept Application (40%)

  A1. Mean / Median / Variance using plain for-loops
      - compute_mean(), compute_median(), compute_variance() written from
        scratch without NumPy inside the functions.
      - Median uses a manual bubble sort so every step is visible.
      - All three verified against np.mean / np.median / np.var.

  A2. Same computations rewritten with higher-order functions
      - mean_hof()     uses reduce(lambda acc, x: acc + x, ...)
      - variance_hof() uses map() for squared differences, reduce() to sum
      - median_hof()   uses the built-in sorted() (itself a HOF)

  A3. Student marks dataset
      - Filter students above class average using dict comprehension.
      - Grade list (A / B / C) built with list comprehension + assign_grade().
      - Grading bands: A >= 80, B >= 60, C below 60.

  A4. Standard deviation
      - compute_std() uses Newton's method (50 iterations) for the square root
        — no math.sqrt, no numpy inside the function.
      - Verified against np.std(); difference is < 1e-10.

  A5. Group comparison
      - A = [12,23,3,34,45,56,5]
      - B = [12,1,3,1,1,2,3,4,5,3,4]
      - Mean, variance, and difference in means computed and verified.

PART B — Stretch Problem (30%)

  two_sample_t_test(sample1, sample2, alpha=0.05)
      - Step 1: sample mean and sample variance (n-1 denominator) for both groups
      - Step 2: pooled standard error = sqrt(var1/n1 + var2/n2)
      - Step 3: t-statistic = (mean1 - mean2) / SE
      - Step 4: Welch-Satterthwaite degrees of freedom
      - Step 5: two-tailed p-value via scipy t-distribution CDF
      - Step 6: interpret against alpha, print plain-English conclusion
      Applied on:
        (a) Groups A and B from Part A5 — cross-checked with scipy.stats.ttest_ind
        (b) Synthetic groups drawn from Normal(50,10) vs Normal(65,10)
            where a significant difference is expected and confirmed.

PART C — Interview Ready (20%)

  Q1. Loops vs List Comprehension vs Higher-Order Functions
      When to use each, with concrete rule-of-thumb decision guide.

  Q2. flatten_and_remove_evens(nested)
      Flattens a one-level nested list and removes even numbers using
      ONLY list comprehension — no for loops anywhere in the function.

  Q3. Hypothesis testing explained
      null hypothesis, alternative hypothesis, significance level, p-value
      with a fully worked numeric example and the key misconception clarified
      (p-value is NOT the probability that H0 is true).

PART D — AI-Augmented Task (10%)

  Prompt: "Explain descriptive statistics and hypothesis testing with a
           Python example using real-world data."

  AI output reproduced and executed on a synthetic house price dataset.
  Evaluation covers:
    - What was correct (framing, test mechanics)
    - What was missing (population vs sample variance distinction)
    - What was improved (added random seed, added IQR, scaled axis labels)


--------------------------------------------------------------------------------
PM SESSION  —  W4_D19_PM_Distributions.ipynb
Topics: Probability Distributions, Descriptive Statistics
--------------------------------------------------------------------------------

PART A — Concept Application (40%)

  A1. Synthetic Normal dataset (n=1000)
      - Generated from Normal(50, 10) using np.random.normal.
      - Mean, variance, std computed and compared to theoretical values.
      - Histogram plotted with theoretical PDF curve overlaid.
      - Observation: bell-shaped, ~68% within 1 std confirmed visually.

  A2. Binomial PMF — manual implementation
      - binomial_pmf(k, n, p) uses manual factorial() and n_choose_k().
      - PMF computed for all k in Binomial(10, 0.4).
      - Sum of all PMF values verified = 1.0000000000.
      - Bernoulli(p=0.4) shown as the special case Binomial(n=1, p=0.4).

  A3. Normal PDF — manual implementation
      - normal_pdf_manual(x, mu, sigma) uses only math.exp and math.sqrt.
      - No scipy or numpy inside the function.
      - Values at x = -2, -1, 0, 1, 2 compared to scipy.stats.norm.pdf —
        all match to 8 decimal places.
      - Plotted against scipy curve: exact visual overlap confirmed.

  A4. Mean, Median, Mode, Skewness
      - Dataset: right-skewed income data (22 values from 22k to 350k Rs).
      - Mode computed with manual_mode() (frequency counting loop).
      - Skewness computed as Pearson's second coefficient: (mean-median)/std.
      - Interpretation: positive skew — median is the better central
        tendency measure for skewed income distributions.

  A5. Coin flip simulation
      - 1000 flips using np.random.randint(0, 2).
      - Estimated P(heads) compared to theoretical 0.5.
      - Convergence plot shows running P(heads) stabilising at 0.5
        — illustrates the Law of Large Numbers.

PART B — Stretch Problem (30%)

  Normal vs Uniform comparison (n=2000 each)
      - Normal(5, 2) vs Uniform(0, 10) — same mean, different shape.
      - Side-by-side histograms plotted with mean lines.
      - Written comparison covering: shape, spread, central tendency.
      - When to use each: Normal for natural variation and ML noise;
        Uniform for random sampling, uninformative priors, weight init.

PART C — Interview Ready (20%)

  Q1. PMF vs PDF
      Discrete vs continuous, probability at a point vs density,
      integral interpretation, analogy (board game tiles vs rod density).

  Q2. probability_from_frequency(outcomes, target)
      Relative frequency approach for estimating probability from data.
      Demonstrated on a 50-student subject-preference survey.
      Union probability computed as P(Maths or Science).

  Q3. Central Limit Theorem and why it matters in ML
      Statement, n>=30 rule, and four concrete ML applications:
      confidence intervals, A/B testing, mini-batch gradient estimates,
      bootstrapping. Verified with Exponential population + normality test.

PART D — AI-Augmented Task (10%)

  Prompt: "Explain probability distributions (normal, uniform, binomial)
           with Python visualizations."

  All three distributions plotted and verified.
  Evaluation covers:
    - What was correct (all three distributions accurately described)
    - What was improved (added fill_between shading so area = probability
      is visually clear; added 1-sigma band annotation)
    - What was missing (Poisson as limit of Binomial, CDF plots, the
      CLT connection showing Binomial approaches Normal as n grows)


--------------------------------------------------------------------------------
HOW TO SUBMIT
--------------------------------------------------------------------------------

1. Push both .ipynb files to your GitHub repository under the path:
     /week4/day19/

2. Confirm all cells have outputs (run each notebook fully before pushing).

3. Submit the GitHub repository link on LMS before Day 20 · 09:15 AM.

================================================================================
