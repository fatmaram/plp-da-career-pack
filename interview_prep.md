# Interview preparation

## Five technical questions

### 1. What does a LEFT JOIN do?
It keeps every row from the left table and adds matching data from the right table. Unmatched right-side columns contain NULL. If the right key has multiple matches, the join can multiply left-side rows. In PesaPap, I would aggregate activity to one row per user before joining to signups, so users with no transactions still count in the retention denominator.

### 2. How do you handle missing data?
I quantify missing values by field and segment, check why they are missing, and decide what the metric needs. A missing transaction amount is different from a valid zero. I would log any exclusions or imputations, compare the results before and after the treatment, and disclose any effect on the conclusion.

### 3. When would you use the mean or median?
The mean adds all values and divides by the count. The median is the middle value after sorting, or the average of the two middle values for even counts. I would use the median to describe a typical order when a few large purchases skew the distribution. I would use the mean for average order value because it reconciles with total revenue divided by order count.

### 4. What does a p-value mean?
Assuming the null hypothesis and test assumptions hold, the p-value is the probability of observing a test statistic at least as extreme as the one observed. I interpret it alongside effect size, uncertainty and the study design. In the simulated PesaPap onboarding test, I would also check allocation balance before recommending rollout.

### 5. How would you investigate a sudden sales drop?
First I would confirm the metric, period and completeness of the reporting pipeline, and compare with comparable weekdays or seasonal periods. Then I would break the change down by branch, channel and product. I would separate fewer orders from a lower average order value, since revenue equals orders multiplied by average order value. Finally I would investigate stockouts, price changes, promotions or tracking issues and quantify which segments contributed most.

## Two behavioural stories

### Tell me about a time you had to deal with unreliable data
**Situation.** The PesaPap onboarding assignment contained transactions dated before the linked user signed up.

**Task.** I needed to report transaction KPIs from records that met a defensible timing rule.

**Action.** I joined transactions to accounts in SQLite, counted the affected rows and kept the raw records available for audit. I used a SQL view to exclude pre-signup transactions and reconciled total valid transaction value against pandas.

**Result.** The audit flagged 3,737 of 12,000 simulated transactions. I could explain exactly which rows were excluded and why the filtered transaction totals were suitable for the analysis.

### Tell me about a time you communicated a technical finding to a non-technical audience
**Situation.** The PesaPap capstone asked where a Head of Growth should focus retention efforts.

**Task.** I needed to translate cohort calculations and an association test into a decision someone could act on.

**Action.** I defined month-one activity using all signups as the denominator, cross-checked the rates in SQL and pandas, and built a dashboard with a channel filter and an executive summary.

**Result.** The dashboard showed 63.5% activity for Referral and 43.2% for Social in the simulation. I framed the difference as a reason to run a randomized pilot before shifting acquisition spend.

