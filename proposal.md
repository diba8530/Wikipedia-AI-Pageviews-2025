# Monthly Readers of the Wikipedia Article on Artificial Intelligence in 2025

**Author:** Dion Baafi  
**Course:** Web Data Science

## Research Question and Purpose

How many times was the English Wikipedia article on Artificial Intelligence viewed each month throughout 2025?

This project will examine 12 monthly data points to identify changes in Wikipedia traffic throughout the year. This information could benefit researchers studying online information seeking, technology journalists, and educators who design AI courses.

Meier (2024) analyzed Wikipedia pageviews to investigate public interest in climate change and found that certain events were accompanied by increases in pageviews. However, pageviews indicate information-seeking activity rather than what individuals know or believe.

I expect views to fluctuate throughout the year. I would be surprised if traffic remained relatively consistent across all 12 months.

## Data Source and Collection

I will use Wikimedia's Analytics API to collect pageview data for the English Wikipedia article on Artificial Intelligence.

The following filters will be used:

- Project: English Wikipedia
- Article: Artificial intelligence
- Access type: All access methods
- Agent type: User
- Start date: January 1, 2025
- End date: December 31, 2025
- Granularity: Monthly

The user filter excludes known bots and automated traffic.

I will use Python to retrieve the data and store the results in JSON and CSV formats. I will document the API URL, collection date, and filters so the research can be reproduced.

I will check for duplicate records, missing months, and negative pageview counts. Missing values will not be replaced with zero.

This project connects to Chapter 3, The Post-API Age, and Chapter 10, Wikipedia APIs.

## Analysis Plan

I will create a table and line graph displaying monthly pageviews from January through December.

My analysis will include:

- Total pageviews throughout 2025.
- The highest and lowest months.
- Percentage changes between months.
- Average daily pageviews for each month.
- Overall trends and fluctuations.

The formula for monthly percentage change will be:

Percentage change = ((Current month - Previous month) / Previous month) × 100

I will also divide monthly totals by the number of days in each month to account for differences in month length.

If increases in traffic occur around major AI news events, I will consider them possible relationships rather than evidence of causation.

## Ethics and Feasibility

Wikimedia provides this data under the CC0 1.0 license. The project will respect Wikimedia's Terms of Use, Privacy Policy, and API access policies.

I will use the official API instead of scraping Wikipedia pages. The collection script will include an identifying User-Agent with contact information.

The data contains aggregated pageview counts rather than personal information. No names, usernames, or IP addresses will be collected.

Pageviews do not represent unique visitors because individuals can visit the same article multiple times. The English Wikipedia article also does not represent everyone's interest in artificial intelligence.

## Retrieved Data Record

An initial API request was made on October 25, 2026. The request returned HTTP 200 and 12 monthly records.

API URL:

https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/en.wikipedia/all-access/user/Artificial_intelligence/monthly/20250101/20251231

Example record:

{
  "project": "en.wikipedia",
  "article": "Artificial_intelligence",
  "granularity": "monthly",
  "timestamp": "2025010100",
  "access": "all-access",
  "agent": "user",
  "views": 402159
}

The primary fields used for analysis will be timestamp and views.

## Risk and Backup Plan

The main risks are API availability and potential coding errors.

If the API becomes unavailable, I will use previously saved data. If my collection code does not work, I will use Wikimedia's Pageviews Analysis tool to export the data in CSV format when the service is available.

https://pageviews.wmcloud.org/

If any monthly records are missing, I will document the missing information and inform my instructor.

## AI Disclosure

Grammarly was used for grammar and proofreading in the original proposal. ChatGPT assisted with reformatting the proposal for GitHub and improving its organization and clarity.

## References

Meier, F. M. (2024). Using Wikipedia pageview data to investigate public interest in climate change at a global scale. Proceedings of the 16th ACM Web Science Conference, 365–375.

https://doi.org/10.1145/3614419.3644007

Wikimedia Foundation. (n.d.). Access policy. Wikimedia Analytics API.

https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/documentation/access-policy.html

Wikimedia Foundation. (n.d.). Page views. Wikimedia Analytics API.

https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/concepts/page-views.html
