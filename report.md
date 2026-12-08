1. Introduction

Artificial intelligence has grown significantly and is an integral part of people's lives. People use AI for an assortment of activities including entertainment, research, work and school. As AI continues to develop, I was interested in seeing whether interest in it fluctuated throughout 2025 by analyzing Wikipedia pageviews related to AI.

AI is an interesting topic to me because it's becoming a larger part of the world we live in – in our education, at work, and beyond – so I wanted to look into it further.

Although Wikipedia might not be a completely representative source of web traffic, since it is only one data point, its pageview data is publicly available and can serve as a useful indicator of people's interest and curiosity about particular topics.

For this project, I analyzed pageview data for the English Wikipedia article titled "Artificial intelligence." Wikipedia pageview data provides a numeric count of how many times an article was viewed during a certain time period. I obtained 2025 pageview data for the "Artificial intelligence" page and cleaned it using Python.

Rather than investigating the root causes of interest in artificial intelligence, my goal was to uncover trends in Wikipedia pageviews related to the topic.

2. Research Question

My main research questions were:

How did interest in artificial intelligence change over the course of 2025 as evidenced by Wikipedia pageviews? Were there significant differences in the number of Wikipedia pageviews for artificial intelligence on weekends compared to weekdays?

To answer these questions I wanted to know:

Which months had the highest and lowest pageviews?
Did pageviews increase or decrease throughout the year?
How much did pageviews change between months?
Do people view Wikipedia's "Artificial intelligence" page more often on weekdays or weekends?
What does this suggest about online information-seeking behavior for AI?

Since AI is talked about more and more in the media, in schools and at work, I expected to see variation throughout the year, as well as differences between weekdays and weekends.

Potential users of this analysis include technology journalists, researchers, educators, students, and anyone else interested in patterns in information-seeking behavior related to AI.

3. Data Collection

My primary data source was Wikimedia Pageviews, a service that provides Wikipedia pageview data:

https://pageviews.wmcloud.org/

I chose the English Wikipedia article on artificial intelligence because it does not refer to any specific product or company; it covers the topic of artificial intelligence in general.

The data came as two CSV files, which are easy to analyze using Python. The first covered January 1, 2025 to December 25, 2025, and the second covered January 28, 2025 to November 29, 2026. Because the two files overlapped, some dates appeared in both, and I had to remove these duplicates to avoid double-counting in my final DataFrame.

In my proposal, I noted that the data could be accessed through the Wikimedia Pageviews API. Instead, I used the two CSVs downloaded from Wikimedia Pageviews, which allows other users to reproduce the notebook with no further action required.

The original data contained two main columns:

Column	Description
Date	The date when the pageviews were recorded
Artificial intelligence	The number of pageviews recorded on that date

The data contains no personally identifiable information, so it allows us to analyze behavior around a Wikipedia article without raising privacy concerns.

4. Data Cleaning

Data cleaning was crucial in this project since the files contained duplicate dates and data outside the time period of interest. I used pandas, a Python library, to combine the files, remove duplicates, and carry out computations.

The cleaning steps were:

Combine the two CSV files (1,030 rows).
Convert the date column to a date type in order to extract the year, month and day of the week.
Make sure all pageview values are numeric so calculations can be performed.
Remove all dates outside of 2025 (333 rows).
Remove duplicate dates that appeared in both files (332 rows).

After these steps, the final dataset had 365 records, one for every day of 2025.

Data cleaning stage	Number of records
Combined original data	1,030
Records outside 2025	333
Duplicate records removed	332
Final daily dataset	365
Final monthly observations	12

All values in the pageviews column were positive, and no rows contained missing or negative values, so no rows needed to be filled in or dropped for that reason.

In addition to the cleaned data file, I uploaded the original two CSV files to the repository so anyone can look at the original data and carry out their own analysis. I also created a data dictionary summarizing the original columns, their data types, and the cleaning undertaken.

5. Research Methods

The analysis was done in Python, using pandas to read, clean, aggregate and summarize the data, and matplotlib to create visualizations.

Monthly Pageview Analysis

To explore how many pageviews the article received each month, and whether certain months had significantly more pageviews than others, I used the pandas groupby function to group the daily data by month and sum the pageviews in each month. This showed when over the course of the year the article gained the most (and least) traction.

I also calculated the percentage change between consecutive months to understand the size of increases and decreases:

Percentage change = ((Current month's pageviews – Previous month's pageviews) / Previous month's pageviews) × 100

Since December 2024 falls outside the time period of this project, there is no preceding month for January, so January's percentage change is undefined.

Finally, I calculated average daily pageviews for each month. Since months have different numbers of days, this makes comparisons more meaningful by accounting for the fact that, for example, February has fewer days than January.

Weekday and Weekend Analysis

I used the date column to divide the observations into two categories, based on UTC dates:

Weekdays: Monday through Friday (261 days)
Weekends: Saturday and Sunday (104 days)

Because a year has more weekdays than weekend days, I compared the average daily pageviews for each category instead of the totals. Dividing the pageviews in each category by its number of days lets us compare the two fairly.

6. Findings and Results
Overall Pageviews

In 2025, the English Wikipedia article on artificial intelligence received a total of 3,895,334 pageviews. There was a noticeable dip in the first half of the year and a noticeable increase in the second half.

Monthly Pageview Results
Month	Total pageviews
January	402,159
February	365,248
March	348,376
April	294,960
May	295,206
June	272,443
July	288,589
August	296,561
September	334,185
October	349,106
November	323,056
December	325,445
Total	3,895,334

January 2025 had the highest number of pageviews (402,159), while June 2025 had the lowest (272,443). From January to June, pageviews decreased by 32.25%.

After June, pageviews began to creep back up, with small increases in July and August and a more significant increase in September. October was the strongest month of the second half with 349,106 pageviews, a 28.14% increase from June. November and December stayed above 320,000, showing that the article continued to attract steady attention through the end of the year. However, pageviews never returned to January's level.

Figure 1: Monthly Wikipedia AI Pageviews

The line graph produced in my Jupyter notebook displays monthly pageviews for 2025. The horizontal axis represents months and the vertical axis measures pageviews.

Figure 1 shows that pageviews did not follow a steady increase or decrease. Instead, they dropped considerably from January to June and then recovered through the second half of the year. Without the visualization, it would be difficult to see this pattern just by looking at the individual numbers for each month.

Average Daily Pageviews

February had the highest average daily pageviews (about 13,045), slightly above January (about 12,973), even though January had the highest monthly total. This is because February has fewer days. June had the lowest average daily pageviews, at about 9,081.

This shows why average daily pageviews can be more insightful than monthly totals: February had the most views per day even though January had more views overall.

Weekday Versus Weekend Results

The second major finding was that the article received significantly more pageviews on weekdays than on weekends.

Day type	Number of days	Average daily pageviews
Weekdays	261	11,419.53
Weekends	104	8,796.50

Weekdays averaged about 11,420 pageviews and weekends about 8,797, meaning weekday traffic was 29.82% higher than weekend traffic.

One possible reason is that students and professionals look up the topic more often while doing schoolwork or their jobs during the week. However, without data on who the users are or what brought them to the page, the reason for this difference is unknown.

Figure 2: Average Daily AI Pageviews by Day Type

Figure 2, a bar graph from my Jupyter notebook, compares average daily pageviews on weekdays and weekends. The horizontal axis shows the two categories (weekday and weekend), and the vertical axis shows average daily pageviews.

The graph shows that AI pageviews fluctuated not only over the course of the year, but also across the week, with much more traffic on weekdays than on weekends.

7. Discussion

The results showed that interest in artificial intelligence on Wikipedia changed considerably throughout 2025.

It's important to note that just because a technology is becoming more widespread, it does not necessarily mean more people will want to read about it.

There are several possible explanations for the dip in the first half of the year. As people became more familiar with AI, they may have had less need to look it up. They may also have turned to other sources, including AI tools themselves, instead of Wikipedia. Alternatively, news, events, or things happening in people's lives (holidays, the school calendar, work projects) may have drawn attention toward or away from AI at different times. Further research would be needed to determine whether any of these hypotheses are accurate.

The difference between weekdays and weekends is also interesting. It suggests that activities carried out during the week, such as school and work, lead people to look up AI on Wikipedia. This seems plausible to me from a personal standpoint, since as a student I can see situations in my own life where I research specific topics during the week for school, and the same is likely true for professionals. Of course, based on pageviews alone, we can't say for sure whether these visits came from students or professionals.

After discovering these patterns, it would be interesting to dig deeper into the drivers behind them, such as what causes interest in AI to rise and what causes it to dip.

8. Ethics and Privacy

Ethics was an important consideration throughout this project.

The Wikimedia Pageviews data I used is publicly available and consists only of aggregated pageview counts. No personally identifiable information (names, usernames, IP addresses, browsing history, etc.) was collected or stored, which avoided potential privacy concerns.

I also made sure to present the results accurately. Pageview counts do not correspond to the number of unique people interested in AI, since one person can view the article more than once.

If I had collected this data directly from Wikimedia's API instead of downloading the CSVs, I would need to do so responsibly by:

Following Wikimedia's API usage policies and terms of service;
Obeying any restrictions in the relevant robots.txt file;
Staying within limits on the number of requests sent to the API;
Using a user agent that identifies me and provides a contact email.

For transparency, the raw CSV files have been uploaded to the repository. In the cleaned dataset, I removed rows outside of 2025 since they do not add value to the analysis.

9. Limitations

First, the data measures the number of times the page was viewed, not the number of different people who viewed it, since one person can view the page multiple times.

Second, the project analyzed only the English Wikipedia page, so the results might not be fully representative of interest in AI. Other sources, such as Google, YouTube, ChatGPT, social media and news websites, could also offer valuable insights. A decrease in Wikipedia pageviews does not necessarily mean that interest in AI as a whole decreased in 2025.

Third, the dataset does not explain why users visit the page. For example, interest might rise when there is news about an AI breakthrough, or fall when students have exams and less time to browse. This kind of information could help explain the observed trends.

Fourth, the analysis covers only one year. Looking at multiple years could reveal long-term trends in interest in AI on Wikipedia.

Finally, days were classified as weekdays or weekends using UTC. For people in other time zones, the classification of a given day might differ.

These limitations are important to keep in mind, as they could skew how the results are interpreted.

10. Future Research

There are several ways this project could be extended:

Look at trends over multiple years to see whether there has been a net increase or decrease in interest over time.
Compare the AI article to related Wikipedia pages, such as machine learning, ChatGPT, or generative artificial intelligence.
Compare Wikipedia pageviews with other sources, such as Google Trends.
See how pageview trends line up with AI-related news events, to test whether fluctuations can be explained by particular events.
Compare interest in AI across Wikipedia pages in different languages, which could show whether people in different languages and regions seek information about AI differently.

Several of these extensions would also help address the limitations described above.

11. Conclusion

Interest in AI on Wikipedia had ebbs and flows during 2025. The English Wikipedia AI article received approximately 3.9 million pageviews that year. January had the most pageviews of any month and June had the fewest, with a drop of about 32% between them, before pageviews recovered in the second half of the year. On average, weekdays received about 30% more pageviews than weekends.

This project used data on online activity to learn about online behavior, and showed the steps needed to make that data usable, including handling duplicate records, calculating averages, and communicating results through clear visualizations.

I've learned that having data is only half the battle. It's equally (if not more) important to understand what the data represents and any caveats or biases associated with it. By using free, publicly available data, I was able to produce a useful and informative analysis, which shows the value of careful, clean data analysis.

12. References

Wikimedia Foundation. Pageviews Analysis.
https://pageviews.wmcloud.org/

Wikimedia Foundation. Analytics API: Page Views.
https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/concepts/page-views.html

Wikimedia Foundation. Analytics API Access Policy.
https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/documentation/access-policy.html

Wikipedia. Artificial Intelligence.
https://en.wikipedia.org/wiki/Artificial_intelligence

AI - I used Ai to organize some the data
