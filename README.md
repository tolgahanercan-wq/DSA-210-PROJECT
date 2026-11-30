# Twitter or Ballot Box?
### How well did Twitter's trending agenda reflect real votes in Türkiye's 2023 election?

I compare what was *trending* on Twitter in 12 Turkish cities during the 2023 election campaign with how those cities *actually voted*, to measure where, and why, social media gave a distorted picture of the electorate.


---

## 1. Motivation
Social media is often read as a mirror of public opinion. In the run-up to Türkiye's 14 May 2023 general election, Twitter's trending topics were dominated by political hashtags, but did they reflect how people voted?

If Twitter's agenda systematically leaned one way in some cities and not in others, then "what Twitter says" is a poor proxy for "what voters think", and the size of that gap becomes a measurable fact in its own right.

The original #Secim2023 paper analyses city-level trends by comparing cities **with each other** and with the national agenda. This project compares them **with the ballot box**.

## 2. Research Question
RQ1 – How large is the gap between Twitter and the ballot box?

H0: There is no systematic gap between Twitter trends and actual votes; the median gap across cities is zero.

H1: Twitter trends deviate systematically from actual votes: the share of opposition-leaning trends is higher than the opposition's actual vote share, because Twitter users are on average younger and more urban than the electorate.

Test: For each city, gap = digital lean − actual vote share; Wilcoxon signed-rank test across the 12 cities.

RQ2 – What explains the gap?

H0: The gap is not associated with a city's age or education profile.

H2: The gap is larger in cities with younger and more educated populations, the groups over-represented on Twitter.

Test: Correlation of the gap with TÜİK indicators (share of voters aged 18–29, mean years of schooling).

RQ3 – How did the gap evolve over the campaign?

H0: The gap during the poll ban is no different from the gap in earlier campaign periods.

H3: The gap peaks during the 10-day pre-election poll ban (4–14 May 2023), when polls fall silent and attention shifts to social media.

Test: Compare the gap in the ban period with earlier campaign windows.



## 3. Data
| Source | What I use | Link |
|---|---|---|
| **#Secim2023** (primary) | City-level trending topics (10-min snapshots, 12 cities + national), politician account list, party membership | [Dataverse](https://doi.org/10.7910/DVN/QJA1ZW) · [GitHub](https://github.com/ViralLab/Secim2023_Dataset) · [Paper](https://www.nature.com/articles/s41598-024-58006-w) |
| YSK election results | 2023 (and 2018) provincial results: presidential rounds 1 & 2, parliamentary | [turkeyelections](https://github.com/ozancanozdemir/turkeyelections) (sourced from YSK) · [YSK](https://www.ysk.gov.tr) |
| Opinion polls | National polls up to the 4 May 2023 ban | [Presidential](https://en.wikipedia.org/wiki/Opinion_polling_for_the_2023_Turkish_presidential_election) · [Parliamentary](https://en.wikipedia.org/wiki/Opinion_polling_for_the_2023_Turkish_parliamentary_election) |
| TÜİK | Provincial age structure, education, urbanisation | [data.tuik.gov.tr](https://data.tuik.gov.tr) · [cip.tuik.gov.tr](https://cip.tuik.gov.tr) |
| Boundaries | Province polygons for maps | [geoBoundaries / HDX](https://data.humdata.org/dataset/cod-ab-tur) |


## 4. Methodology
1. **Parse trends:** load per-city trend snapshots and compute how long each trend stayed in the top 10.
2. **Label political lean:** classify each trend as *government-leaning*, *opposition-leaning*, *neutral-political* or *non-political*:
   - (a) rule-based matching against politician and party names from `TwitterAccountList.csv` and known campaign hashtags;
   - (b) manual labelling of a random validation sample, with labelling accuracy reported.
3. **Digital lean per city:** time-weighted share of government- vs opposition-leaning trends.
4. **Compare with the ballot:** digital lean vs official vote share, giving a gap per city (RQ1).
5. **Explain the gap:** correlations and a simple regression on TÜİK indicators (RQ2). With n = 12, results are exploratory and reported with uncertainty.
6. **Over time:** rolling-window lean compared with national polls; event windows for the poll ban and the two rounds (RQ3).
7. **Party-level index:** digital visibility vs vote share vs membership (RQ4).

## 5. Key Timeline
| Date | Event |
|---|---|
| 6 Feb 2023 | Kahramanmaraş earthquakes |
| 4 May 2023 | Pre-election poll ban begins |
| 14 May 2023 | General election + presidential round 1 |
| 28 May 2023 | Presidential round 2 |


## 6. Limitations
- **Small sample:** only 12 cities have trend data, so cross-city statistics are exploratory.
- **Trends are not users:** trending topics are what Twitter's algorithm surfaces, not what users post, and they can be shaped by coordinated campaigns and bots.
- **Labelling involves judgement:** lean labels are subjective, so the labelling rules and the validation sample are published.
- **No tweet text:** under Twitter's terms the dataset shares tweet IDs only, so the analysis relies on trends and metadata rather than content.
