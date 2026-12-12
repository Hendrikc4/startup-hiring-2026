# Startup hiring and funding in December 2026

A look at hiring, funding and pay disclosure using early December 2026 career-page data from StartupSeeker. The job-title analysis covers 147,835 postings. The downloadable company-level snapshot is a separate export with 141,476 open roles across 8,043 companies. Use the company-level file for company aggregates. It has no job titles and cannot reproduce the title-based chart.

Data and charts are free to reuse with credit (CC BY 4.0, "StartupSeeker"). Disclosure: I run [StartupSeeker](https://startup-seeker.com/?utm_source=github&utm_campaign=hiring-report-2026-12), the free startup database this comes from.

## 1. Startups that just raised post 2–4x more jobs than same-size startups that raised years ago

![Median open roles by company size and time since last round](charts/chart1-hiring-after-raise.png)

| Company size | Raised in last 6 months | 6–24 months ago | 2+ years ago |
| --- | --- | --- | --- |
| <50 people | 7 | 5 | 3 |
| 50–199 | 13 | 8 | 5 |
| 200–999 | 45 | 19 | 11 |
| 1,000+ | 114 (only 35 companies) | 49 | 51 |

Median open roles per company; n = 6,217 companies with a known last round and headcount. Split by size because companies that raised recently also tend to be bigger. It's a correlation: money and hiring plans move together, and this can't say which causes which. The gap is about the same when only postings from the last 30 days are counted (average 5.6 vs 2.3 fresh postings for 50–199 people, 16.8 vs 7.9 for 200–999), so it isn't just stale listings.

## 2. Under 1% of open roles say junior, entry-level or new grad

This section uses the separate 147,835-posting title analysis.

![Share of open roles by level in the title](charts/chart5-junior-vs-senior.png)

- 41.8% of titles say senior, staff, lead, manager, director or executive.
- 2.4% are internships.
- 0.74% say junior, entry-level, new grad, graduate or early career. That's **56 senior-or-above postings for every one that names a junior level**.
- Small startups (<50 people) are the least lopsided: 38 to 1.

Caveat, and it matters: the level is read from the job title. 55% of titles name no level at all ("Software Engineer"), and some of those hire people with a year or two of experience. So this measures how often companies *say* they want juniors, not how many juniors they hire.

## 3. Pay transparency follows the law

![Share of postings that list pay](charts/chart2-pay-transparency.png)

30% of US startup postings list a salary or range. In states that require pay ranges in job ads it's higher (Washington 42%, California 34%, Colorado 33%, New York 30%) than in states that don't (Texas 18%, Florida 7%, Ohio 7%). Outside the US: Canada 19%, UK 11%, Germany 9%, France 8%, India 2%.

## Bonus: whose portfolios are hiring

![Investors ranked by open roles across their portfolio companies](charts/chart3-investors-hiring.png)

## Method

- **Company coverage:** StartupSeeker tracks a startup-focused set of career pages. The company-level export includes companies without a recorded round and some publicly listed companies. The funding-recency comparison uses records with a known round date and headcount.
- **Jobs:** read from the companies' own applicant-tracking systems (Greenhouse, Lever, Ashby, Workable and others) and career pages, then deduplicated. Snapshot of roles open on 2026-12-12.
- **Funding:** last round type, date and size from press releases, SEC Form D filings and company announcements. Lead investors are as reported.
- **Level:** keyword rules on the title. Internships via "intern", "working student", "co-op" and similar.
- **Pay:** the calculation uses a recorded minimum pay value derived from listed salary, hourly pay or ranges.

## Known limits

- Coverage is best for the US and Western Europe. India, Japan, Korea and LatAm are thin.
- Some round labels are wrong (we fix them as we find them). Companies with no known headcount or round are left out of chart 1.
- A posting being open doesn't mean the role is actively being filled. About a third of postings are more than 90 days old, which matches what others have found for company career sites.

## Files

- [data/startup-open-roles-by-company-2026-12.csv](data/startup-open-roles-by-company-2026-12.csv): one row per company (8,043 companies, 141,476 open roles): HQ, last round type and date, total funding, headcount, open roles, internships, entry-level roles, % remote, % with pay. No personal data.
- Live, filterable version of the job data: [startup-seeker.com/job-database](https://startup-seeker.com/job-database?utm_source=github&utm_campaign=hiring-report-2026-12) (no signup to browse).

Questions, corrections or a cut of the data you'd like to see: open an issue.
