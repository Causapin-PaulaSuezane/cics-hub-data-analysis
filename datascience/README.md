# CICS Hub: What Makes an Announcement Get Noticed?

**Which post formats, categories and posting times get the most engagement, and how many viewers actually act?**

> **Data Science Final Project**, built with the 3rd-year team behind [**CICS Portal**](https://github.com/yeloooooooooooooo/dept-org-portal), the department organization app of CICS, BatStateU TNEU.
> **Data**: Facebook Metrics dataset (Moro, Rita & Vala, 2016), UCI Machine Learning Repository.

| | |
|---|---|
| **Pa-Hub Lang** | `Paula Suezane Causapin`, `Shiela May Ebreo`, `Pauleen Joy Sayat`, and `John Kenneth Valdez` |
| **Course** | CS412 - Fundamentals of Data Science -- Section: CS4102 |
| **Instructor** | Dr. Francis Jesmar Montalbo |
| **Date** | December 14, 2026 |
| **Companion AI project** | [CICS Hub AI](https://github.com/Ken-zaki/cics-hub-ai) · [Forked app with AI features](https://github.com/Ken-zaki/dept-org-portal) |
| **Video** | [Watch here](https://drive.google.com/file/d/1ptNTdEaEDr8up9dWzfWcNaTJS0Imy65e/view?usp=drive_link) |

---

## 1. Summary

CICS Portal lets department organizations post announcements, and students read them in one feed.
The app has no usage history yet, so we used a public dataset of **500 Facebook posts** from one
brand page (2014) as a **stand-in**: a post is like an org announcement, and its reach and
interactions show how well it was noticed. After cleaning, **495 posts** were analysed.

**Key findings:**

1. **Text and photo posts beat bare links:** Status posts had the highest median engagement rate
   (**15.5%**), then Photo (**12.2%**). Link posts were lowest at **2.3%**.
2. **Midweek, late morning to early afternoon works best:** among hours with 20+ posts, **1 PM**
   (155.5 median interactions) and **10 AM** (139) led, while **noon** was weak (86).
   **Weekday 4** had the most interactions (180).
3. **"Action" posts are seen but not acted on:** they had the highest median reach (**6,030**) but the
   lowest engagement rate (**8.9%**), against Product (**14.4%**) and Inspiration (**13.3%**).
4. **Most viewers do not engage:** the median engagement rate is **12.1%**, so about 88% of people who
   see a typical post do nothing. **37.4%** of posts had under 10% engagement, and wider reach goes with
   a lower engagement rate (**r = −0.44**).

**Recommendation:** keep form links inside full announcements, post important ones midweek in the
late morning or early afternoon, and use the app's checklist and deadline tracking so that
"seen" turns into "done".

---

## 2. Background: the CICS Portal app

CICS Portal is a Flutter + Supabase mobile app for the College of Informatics and Computing Sciences.
Students get a **Campus Feed** of announcements, an **Organization Directory**, announcement details
and a **Personal Checklist**. Officers can create, edit and archive posts and see engagement
statistics. It supports JPCS, ACCESS, INTESS and the CICS Student Council.

Today, org announcements are spread across Facebook pages and group chats, where many are seen but
not acted on. This project asks what makes an announcement get noticed, using public social media
data.

---

## 3. Problem statement and objectives

**Problem.** An announcement only works if students read it and act on it (register, pay, order,
attend). Officers have no evidence on which kinds of posts, and which posting times, get the most
engagement.

**Research questions**

| # | Question |
|---|---|
| Q1 | Which post format (Photo, Status, Link, Video) gets the most engagement? |
| Q2 | What time of day and day of week get the most engagement? |
| Q3 | Do "action" posts (asking people to do something) perform differently? |
| Q4 | Out of everyone who sees a post, how many actually engage? |

**Objectives**

1. Describe engagement by post format, category and posting time.
2. Measure how often viewers actually interact.
3. Turn the findings into posting guidance and feature support for CICS Portal.

---

## 4. Dataset

### 4.1 Source

| | |
|---|---|
| **Name** | Facebook Metrics |
| **Provider** | UCI Machine Learning Repository, dataset #368 |
| **Creators** | Sérgio Moro, Paulo Rita, Bernardo Vala (2016) |
| **Content** | 500 posts published in 2014 on the Facebook page of a well-known cosmetics brand |
| **Loaded with** | the `ucimlrepo` Python package in Google Colab |

### 4.2 Mapping to CICS Portal

| Dataset field | CICS Portal meaning |
|---|---|
| Post type (Photo, Status, Link, Video) | How an announcement is written: with an image, as text, as a bare link (such as a Google Form), or as a video |
| Category: **Action** | Requirement posts: registrations, merch orders, membership fees |
| Category: **Product** | Direct information posts |
| Category: **Inspiration** | General or educational content |
| Reach | Students who saw the announcement |
| Engaged users / interactions | Students who responded to it |

---

## 5. Methodology

### 5.1 Pipeline

```
UCI dataset --> 1. Load --> 2. Clean --> 3. Analyse --> 4. Visualise --> 5. Recommend
```

1. **Load:** fetch dataset #368 with `ucimlrepo`.
2. **Clean:** drop the 5 rows with missing values (500 to 495), rename columns, and map the category
   and paid codes to labels.
3. **Analyse:** compute the measures below for each group.
4. **Visualise:** draw four charts, one per research question.
5. **Recommend:** turn the findings into suggestions for CICS Portal.

### 5.2 Measures

| Measure | Formula | Meaning |
|---|---|---|
| Reach | Lifetime Post Total Reach | People who saw the post |
| Interactions | likes + comments + shares | Total responses to the post |
| Engagement rate (%) | engaged users ÷ reach × 100 | Share of viewers who interacted |
| Median | middle value of a group | Typical value, not distorted by a few viral posts |
| Correlation (r) | Pearson correlation | How strongly two measures move together |

Only hours with **20 or more posts** were interpreted. The dataset gives weekdays as the numbers
1 to 7, without day names.

---

## 6. Findings

### Finding 1: Text and photo posts get the most engagement

![Finding 1](datascience/charts/finding1.png)

Status posts have the highest median engagement rate (15.5%), followed by Photo (12.2%). Link
posts perform worst (2.3%). Video has the highest reach, but only 7 posts, so it is not conclusive.

**For CICS Portal:** an announcement that is only a Google Forms link gets the least engagement.
The app shows each form link inside a full announcement with details, deadlines and contact persons.

### Finding 2: Midweek, late morning to early afternoon works best

![Finding 2](datascience/charts/finding2.png)

Among hours with 20+ posts, 1 PM gets the highest median interactions (155.5), then 10 AM (139).
Noon is weak (86). Weekday 4 performs best (180), while weekdays 1 and 7 perform worst.

**For CICS Portal:** officers should publish important announcements midweek in the late morning or
early afternoon. Deadline tracking means students can still find a post later if they missed it.

### Finding 3: Action posts are seen widely but acted on least

![Finding 3](datascience/charts/finding3.png)

Action posts have the highest median reach (6,030) but the lowest median engagement rate (8.9%),
compared with Product (14.4%) and Inspiration (13.3%).

**For CICS Portal:** requirement posts (merch orders, membership fees, registrations) are seen but
often not acted on. The personal checklist and deadline tracking target this gap directly.

### Finding 4: Most viewers do not engage

![Finding 4](datascience/charts/finding4.png)

The median engagement rate is 12.1%: about 88% of people who see a typical post do not interact.
37.4% of posts had under 10% engagement. Reach is negatively correlated with engagement rate
(r = −0.44), so wider reach does not mean more people act.

**For CICS Portal:** being seen is not the same as being acted on. This supports one organized feed,
search and filters, and a personal checklist, instead of relying on posts in busy group chats.

### 6.5 Full results

| Post type | Posts | Median reach | Median interactions | Median engagement rate (%) |
|---|---|---|---|---|
| Link | 22 | 7,422 | 52.5 | 2.3 |
| Photo | 421 | 4,708 | 124.0 | 12.2 |
| Status | 45 | 11,096 | 186.0 | 15.5 |
| Video | 7 | 30,624 | 271.0 | 3.2 |

| Category | Posts | Median reach | Median interactions | Median engagement rate (%) |
|---|---|---|---|---|
| Action | 211 | 6,030 | 92.0 | 8.9 |
| Inspiration | 155 | 4,800 | 163.0 | 13.3 |
| Product | 129 | 5,282 | 154.0 | 14.4 |

| Overall measure | Value |
|---|---|
| Posts analysed | 495 |
| Median engagement rate | 12.1% |
| Posts under 10% engagement | 37.4% |
| Correlation, reach vs engagement rate | −0.44 |
| Correlation, reach vs interactions | 0.54 |

Every number above can be traced in [`datascience/data/CICS_Hub_data_explained.xlsx`](datascience/data/CICS_Hub_data_explained.xlsx).

---

## 7. Recommendations for CICS Portal

| # | Suggestion | Based on | What it does |
|---|---|---|---|
| 1 | **Never post a bare link** | Finding 1 | Put every form link inside a full announcement with details, deadline and contact person. |
| 2 | **Post at the right time** | Finding 2 | Publish important announcements midweek, late morning or early afternoon; avoid noon. |
| 3 | **Turn requirements into tasks** | Findings 3 and 4 | Use the personal checklist and deadline tracking for fees, orders and registrations. |
| 4 | **Help students find posts later** | Finding 4 | Keep one organized feed with search and filters. Smart search is built in our [AI project](https://github.com/Ken-zaki/cics-hub-ai). |
| 5 | **Record local data** | Limitations | Log views and checklist completions in the app to measure real student engagement. |

### How this connects to the AI project

| | Data Science (this repo) | [AI project](https://github.com/Ken-zaki/cics-hub-ai) |
|---|---|---|
| Question | What makes an announcement get noticed and acted on? | How can the app help officers write posts and students find them? |
| Data | Real public Facebook post metrics (a stand-in) | Synthetic campus announcements for training and evaluation |
| Method | Descriptive analysis | TF-IDF with Logistic Regression (category suggestion) and cosine similarity (smart search, duplicate detection) |
| Output | Findings and recommendations | On-device AI features in the app |

The findings here motivate a cleaner, searchable feed. They are **not** used as inputs to the AI
models.

---

## 8. How to run

Open [`datascience/cics_hub_engagement_analysis.ipynb`](datascience/cics_hub_engagement_analysis.ipynb) in
[Google Colab](https://colab.research.google.com), then choose **Runtime > Run all**.

The first cell installs `ucimlrepo` and downloads the dataset, so no API key or upload is needed.
A saved copy of the raw data is also in `datascience/data/cics_hub_raw.csv`.

---

## 9. Output files and data dictionary

**`datascience/data/cics_hub_raw.csv`**: one row per post (500 rows, 19 columns, as published by UCI)

| Column | Description |
|---|---|
| `Page total likes` | Page likes when the post was published |
| `Type` | Photo, Status, Link or Video |
| `Category` | 1 = Action, 2 = Product, 3 = Inspiration |
| `Post Month`, `Post Weekday`, `Post Hour` | When the post was published (weekday as 1 to 7) |
| `Paid` | 0 = organic, 1 = paid promotion |
| `Lifetime Post Total Reach` | People who saw the post |
| `Lifetime Engaged Users` | People who clicked anywhere on the post |
| `comment`, `like`, `share` | Counts of each response |
| `Total Interactions` | comment + like + share |
| other `Lifetime ...` columns | Impressions and consumption counts (not used in this analysis) |

**`datascience/data/summary.csv`**: one row per group

| Column | Description |
|---|---|
| `dimension` | Post type, Category, Posting hour, Weekday or All posts |
| `group` | The group within that dimension |
| `posts` | Number of posts |
| `median_reach` | Median reach |
| `median_interactions` | Median total interactions |
| `median_engagement_rate_pct` | Median engagement rate (%) |

---

## 10. Limitations

- **A stand-in, not app data.** The posts come from one cosmetics brand's Facebook page in 2014,
  not from a student organization, so the results are indicative, not definitive.
- **Small groups** such as Video (7 posts) and some posting hours are not reliable.
- **Weekdays are numbers only.** The dataset does not say which day is 1.
- **Engagement is not action.** A like or click does not mean a student registered or paid.

---

## 11. Project structure

```
cics-hub-data-analysis/
├── README.md                              this documentation
├── datascience/
│   ├── cics_hub_engagement_analysis.ipynb load, clean, analyse, chart
│   ├── CICS_Hub_data_explained.xlsx       calculations behind the results
│   ├── charts/                            finding1.png ... finding4.png
│   ├── data/                              cics_hub_raw.csv, summary.csv
│   └── docs/                              presentation slides (PDF)
└── lib/, android/, ...                    CICS Portal app source
```

---

## 12. References

- Moro, S., Rita, P., & Vala, B. (2016). Predicting social media performance metrics and evaluation
  of the impact on brand building: A data mining approach. *Journal of Business Research, 69*(9),
  3341–3351.
- Moro, S., Rita, P., & Vala, B. (2016). *Facebook Metrics* [Dataset]. UCI Machine Learning
  Repository. https://doi.org/10.24432/C5QK55
- UCI Machine Learning Repository. *ucimlrepo* Python package. https://github.com/uci-ml-repo/ucimlrepo
- McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th
  Python in Science Conference.*
- Waskom, M. (2021). seaborn: statistical data visualization. *Journal of Open Source Software,
  6*(60), 3021.
- yeloooooooooooooo. (2026). *dept-org-portal* [Source code]. https://github.com/yeloooooooooooooo/dept-org-portal

---

## 13. Acknowledgments

Thanks to the 3rd-year *CICS Portal* team for the app and for coordinating the integration:
`Gian Louie Baes`, `Carl John Cueto`, `Nicko Bryan Davalos`, and `Jmar Oliver`.
