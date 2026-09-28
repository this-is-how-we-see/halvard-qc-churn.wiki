# Decisions behind the Halvard QC and churn analysis

Pull request: [#1](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1)

## Every site is measured the same way, and the answer holds when the window or the notice sites change

- **The nine `notice` sites don't change the answer.** Left out, as in the analysis: 25.7% against 10.8%. Counted as renewed: 24.8% against 10.7%. Counted as lost: 28.4% against 12.0%. Five of the nine ran the affected firmware. → [D15, stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **Each site is measured in the 90 days before its renewal decision.** Nothing after the decision counts, because it cannot have caused the decision. Every site gets the same length of time, so a site is not more likely to count as exposed only because it has more history.
- **Why 90 days.** 287 of the 431 sites decided in January to March 2026. 90 days before a January decision starts in October, inside the extract. A 6-month window starts before the extract for every Q1 decision. A shorter window sees less of each site's time on 4.1.0.
- **The answer holds at 60 and 120 days, and with all the data before each decision.** 24.0% against 12.3%, 25.9% against 10.6%, and 25.2% against 11.3%. At 30 days the window misses most of the defect, and at 180 days only 219 sites have enough data, so both are weaker. Comparing only against sites that also ran IA-Panel-3 gives the same answer, 25.7% against 10.9%. → [D15, stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **65 sites decided before 30 November 2025,** so they have less than 90 days of data. 43 of them decided before 4.1.0 shipped, so they could not have run it. The runs outside each site's window still count everywhere else: the firmware tests, the tickets and the backtest use the full year. → [README, data handling](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/README.md#how-the-data-was-handled), [site_renewal.sql](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1#discussion_r4117541808)
- **1,561 duplicate runs, one copy kept.** Each pair is identical in all nine columns. → [PR comment](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1#discussion_r4117541803), [checks.md](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/checks.md)
- **QC rates use firmware 4.0.0 and later,** because of the dictionary note on `skipped`. The older runs stay in the data and out of the rates. → [PR comment](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1#discussion_r4117541812)

## The failures follow each instrument's firmware, not the calendar, so a bad control lot doesn't explain them

- **My first suspect was a control lot.** With no lot numbers, the test uses the one thing a lot problem must follow: calendar time. → [analysis.py, Part A](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/src/analysis.py)
- **Three tests, one answer.** Adding the calendar month to a model that already has firmware changes nothing (p = 0.91). Affected and unaffected instruments in the same weeks differ. Each instrument's failures start when it installs 4.1.0 and stop when it installs 4.1.2, whatever the date: 27% before, 4% after, across 361 instruments. → [lot_test_event_time.png](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/figures/lot_test_event_time.png), [stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **Only the HX-200, and the HX-200 Plus is the negative control.** The Plus ran IA-Panel-3 at about 4% on the same firmware, so release testing most likely missed that one combination. The 37 sites that ran IA-Panel-3 on the Plus on 4.1.0 or 4.1.1 churned at 10.8%, against 10.9% for sites that ran neither, so new firmware alone didn't cost renewals. → [FINDINGS](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/FINDINGS.md), [D16, stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)

## Tickets started at 14 days and telemetry showed it at 19, but the fix took another 116 days

![Failures, tickets and lost renewals by week](https://raw.githubusercontent.com/this-is-how-we-see/halvard-qc-churn/analysis/output/figures/visible_before_fixed.png)

- **Zero QC rejection tickets before 4.1.0.** In the 2 months before the release, Halvard logged 600 support tickets and none about QC rejection. Then 71 came in, all from sites that ran the affected firmware, the first 14 days after release. → [tickets_by_month.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/tickets_by_month.csv)
- **Telemetry showed it clearly 19 days after release.** The fix shipped 116 days after that, and 23 of the 35 lost sites decided before the fix existed. 49 HX-200s still listed 4.1.0 at the extract date. → [FINDINGS](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/FINDINGS.md), [stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **An aside from a previous employer.** There, every support ticket was linked to a bug report, and every bug to a story and an epic, so a cluster of tickets became one defect record. Halvard's tickets carry no link to a firmware version, so 71 tickets stayed 71 tickets. That link would not have found the cause, which sits in firmware, but it would have shown one defect in the first week.

## Sites that ran the affected firmware lost their renewal at more than twice the normal rate

- **The normal range, the way a QC lab reads it.** HX-200 IA-Panel-3 on other firmware: about 3% a week, one standard deviation of 1.0 point, never above 5.1% in 53 weeks. The upper limit at three standard deviations is 6.2%. All 35 weeks on 4.1.0 and 4.1.1 were above it, at 38% on average. A site runs a median of 6 QC runs per assay in 90 days, too few for its own range. → [ia3_weekly_range.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/ia3_weekly_range.csv), [stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **Set aside: a straight line and a site-level cut.** KICKOFF planned a regression on each site's QC rate, but churn doesn't rise steadily with the rate, and it found no link. Churn is higher above a 5% site rate, but I picked that cut after seeing the data, and it's weak at 3.1% and 6.1%. Both stay in the walkthrough with the reason. → [walkthrough](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/notebooks/walkthrough.md), [stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **Exposure is what a site ran, not its QC rate.** A site that ran IA-Panel-3 on an HX-200 on 4.1.0 or 4.1.1 in its window counts as exposed. → [PR comment](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1#discussion_r4117541820)
- **25.7% against 10.8%.** With region, segment, tier and run volume held equal, 2.3 times the odds, p = 0.005. → [regression_exposure_no_mediators.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/regression_exposure_no_mediators.csv)
- **App use and tickets stay out of the main model.** Both sit on the path from a QC failure to a lost renewal. The gap holds inside each third of app use (pooled odds 1.8, p = 0.04). → [PR comment](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1#discussion_r4117541823), [churn_by_exposure_and_app_use.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/churn_by_exposure_and_app_use.csv)
- **The cost is a range, because normal churn is an estimate.** About 20 more lost sites than normal, 15 to 24 across the 95% interval for normal churn, worth $94,000 to $156,000 in ARR. Pricing the sites three ways moves it much less, $125,000 to $135,000. → [stats.json](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/stats.json)
- **Normal churn is an estimate.** 10.8% from the 295 unexposed sites, likely 8% to 15%, from one renewal cycle. → [churn_vs_baseline_limits.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/churn_vs_baseline_limits.csv)

## Europe took most of the loss, and European research labs most of all

![Churn by region and lab type](https://raw.githubusercontent.com/this-is-how-we-see/halvard-qc-churn/analysis/output/figures/lost_by_region_and_lab.png)

- **Europe, and European research labs.** 41% against 16% for direct sites (p = 0.002). European research labs that ran it: 14 of 19 lost, against 4 of 18 (p = 0.003, and 0.035 after a Holm correction for the 12 region and lab-type groups). NA-East shows no difference, 11% against 13%. → [churn_by_exposure_region_segment.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/churn_by_exposure_region_segment.csv)
- **Slower European support is real, but not shown to be the cause.** QC tickets waited 22.8 hours against 6.2 for a first response. Churned sites that filed a ticket did not wait longer, so we need more data before blaming the distributor. → [first_response_by_channel.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/first_response_by_channel.csv), [eu_support_churn.png](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/figures/eu_support_churn.png)
- **About 80 sites is the smallest group worth a rate.** A power calculation, not a guess: 82 sites to see churn at double normal. Every region-by-lab-type cell is under that, so the map prints one rate, the one with a test behind it. → [min_group_size.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/min_group_size.csv)

## Protect the next renewals first, then give Halvard a fleet QC view that covers every tier

- **First, the renewals.** 106 sites that ran the affected firmware are still customers, five on notice, and 49 HX-200s still listed 4.1.0 at the extract date. In week one, Customer Success gets that list with renewal dates, so Halvard can upgrade those instruments and call each site before it renews. → [PROPOSAL](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/PROPOSAL.md)
- **QC alerting belongs in every tier.** The defect was Halvard's to catch, so the warning cannot depend on what a site pays. A Plus-only alert would also have missed 28 of the 35 lost sites, and only 5 of the 35 filed a QC ticket before deciding. → [FINDINGS](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/FINDINGS.md), [PROPOSAL](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/PROPOSAL.md)
- **Then the fleet QC view.** Failure rate by firmware, model and assay, rolling 7 days. Backtested on last year's data it flags 4.1.0 11 days after release, and it holds the flag on 387 of the 399 days the defect was live. → [BACKLOG_001](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/BACKLOG_001.md), [monitor_backtest_flags.csv](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/output/tables/monitor_backtest_flags.csv)
- **The flag limit comes from the data.** Each model and assay's baseline on validated firmware, plus 3 standard deviations for the window's run count: the p-chart a QC lab uses. A quality lead can override a limit, and the override records who, when and why. About 1.5 other flag episodes a week. → [PR comment](https://github.com/this-is-how-we-see/halvard-qc-churn/pull/1#discussion_r4117541830)
- **Then hold and rollback, instrument simulators, and a monthly churn check.** 238 of 240 hours. The view comes first if the quarter runs short. → [PROPOSAL](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/PROPOSAL.md)

## Marcus gets his slides through Dana, and the notebook only with a walkthrough

- **Slides for the QBR: yes, through Dana first,** so his deck and her exec readout tell the same story. → [CLIENT_REPLY](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/CLIENT_REPLY.md)
- **The notebook for Sales: only after a walkthrough.** Its site-level tables are easy to misread, and the extracts have no territory field. I'd prefer a one-page regional summary that shows what's real statistically, once Dana okays it. The renewal list goes to Customer Success.
- **The patient-results risk goes to the account lead only.** About 60% of affected runs passed QC under the faulty curve fit. How it reaches Halvard's quality team is their call, not a line in a client document. → [ACCOUNT_NOTE](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/ACCOUNT_NOTE.md)

## The work took 5:32 on the clock and about 7:25 in all, and no raw or site-level data went into the repo

- **Two independent reviews at the midpoint.** They changed the check-in's lead and added the follow-up checks. → [KICKOFF](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/_docs/KICKOFF.md), [CHECKIN](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/_docs/CHECKIN.md)
- **The data stays out of the repo, and so does any site-level table.** Aggregates only. → [.gitignore](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/.gitignore)
- **The walkthrough notebook is exported to Markdown** so GitHub shows it reliably. → [walkthrough.md](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/notebooks/walkthrough.md)
- **5:32 on the clock, about 7:25 in all.** The refinements after outside reviews went past the 6-hour limit, and the README lists each one. The invoice covers the 5:32. → [README, time log](https://github.com/this-is-how-we-see/halvard-qc-churn/blob/analysis/README.md#time-log)

## In my own work, the analysts who would run the instrument saw the problems first, and the sponsor pushed back

- A formative study on a new instrument, with the QC analysts who would run it. They saw the problems first.
- The project sponsor said the analysts did not know what they were talking about, and pushed back on acting on it.
- Leadership sided with Product, and the planned orchestration platform was judged too risky.
- Differently: take the evidence to the person who owns the decision, sooner. Here, that is why the patient-results risk goes to the account lead and Marcus's asks go through Dana.
