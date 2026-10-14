# Northstar Business Performance Analysis

This Wiki is the deeper dive into my Northstar analysis.

The main README covers the project at a glance and summarizes the final findings. Here, I wanted to show more of the actual investigation: the questions I started with, the SQL I used to test them, the leads that didn't fully explain the decline, and how I eventually carried the analysis into Google Sheets and Power BI.

## The Business Question

Northstar's sales started slipping toward the end of 2026.

The question I wanted to answer was:

**What is actually driving the Q4 decline?**

There were a lot of possible explanations at the beginning. Maybe Northstar was getting fewer orders. Maybe customers were spending less. Cancellations could have been increasing, or the decline could have been concentrated in a particular product category, region, lead source, or sales rep.

I didn't know which of those explanations would hold up, so I worked through them one by one.

That became the investigation.

## What I Found

The Q4 decline couldn't be traced back to one product, region, or sales rep.

Completed revenue fell from about **$41.8K in September to $26.8K in December**, but average order value stayed relatively stable. That was an important clue. Customers weren't suddenly spending dramatically less per order.

The bigger change was activity.

Northstar had **435 purchasing customers in Q3 compared with 366 in Q4**. The customers who were still buying were also ordering slightly less often, with orders per customer falling from **1.53 to 1.44**.

The decline wasn't confined to one part of the business either.

Every product category saw fewer completed orders. Wearables had the largest percentage decline, dropping from **207 completed orders in Q3 to 143 in Q4**. Every region declined as well.

I also found sizable Q3-to-Q4 declines among customers associated with Google Ads and Organic Search. That makes those groups worth investigating further, but the dataset doesn't contain enough marketing information to conclude that either channel caused the decline.

So the strongest explanation supported by the data is fairly simple:

**Northstar had fewer customers buying in Q4, and the customers who remained were purchasing slightly less often.**

## Dashboard

![Northstar Business Performance Dashboard](../blob/main/images/northstar_dashboard.png)

I built the final Power BI dashboard around the metrics that became most useful during the investigation:

* Completed Revenue
* Completed Orders
* Unique Customers
* Average Order Value
* Monthly Revenue Trend
* Q3 vs Q4 Category Comparison
* Q3 vs Q4 Regional Comparison
* Q3 vs Q4 Lead-Source Comparison

## Tools I Used

**MySQL + MySQL Workbench**

This was where most of the investigation happened. I built the database, joined the source tables, checked the data, and wrote the queries I used to test each possible explanation for the decline.

**Google Sheets**

I used Sheets as a second set of eyes. I recreated parts of the analysis with pivot tables and formulas, checked my SQL results, calculated Q3-to-Q4 changes, and practiced working with lookup functions.

**Power BI**

Once I understood the story in the data, I used Power BI to turn the analysis into an interactive dashboard and create the measures needed for reporting.

**VS Code**

I used VS Code to keep the SQL scripts organized and turn the work I had done in MySQL Workbench into something easier to follow and share as part of the portfolio.

## Follow the Investigation

### [[1. Project Background](https://chatgpt.com/g/g-p-6a8f569548408191927b71791314c079-ai-automation-biz/c/Project-Background)](Project-Background)

Where the problem started, what I knew going in, and the questions I wanted the analysis to answer.

### [[2. Data and Database](https://chatgpt.com/g/g-p-6a8f569548408191927b71791314c079-ai-automation-biz/c/Data-and-Database)](Data-and-Database)

A look at the four source tables, how they relate to each other, the metrics I defined, and how I prepared the data for analysis.

### [[3. SQL Investigation](https://chatgpt.com/g/g-p-6a8f569548408191927b71791314c079-ai-automation-biz/c/SQL-Investigation)](SQL-Investigation)

The core of the project. This follows the investigation from the first revenue check through cancellations, customer activity, product categories, regions, lead sources, and sales reps.

### [[4. Google Sheets Analysis](https://chatgpt.com/g/g-p-6a8f569548408191927b71791314c079-ai-automation-biz/c/Google-Sheets-Analysis)](Google-Sheets-Analysis)

How I used Sheets to double-check SQL results and explore the same data from another angle.

### [[5. Power BI Dashboard](https://chatgpt.com/g/g-p-6a8f569548408191927b71791314c079-ai-automation-biz/c/Power-BI-Dashboard)](Power-BI-Dashboard)

How the investigation became a dashboard, including the measures and visuals I used to communicate the findings.

### [[6. Findings and Next Questions](https://chatgpt.com/g/g-p-6a8f569548408191927b71791314c079-ai-automation-biz/c/Findings-and-Next-Questions)](Findings-and-Next-Questions)

Where I landed, what I think the data actually supports, what it doesn't tell us, and what I would want to investigate next.

---

## About the Data

Northstar is a fictional company, and the dataset was created specifically for portfolio practice.

It contains **2,400 sales transactions, 650 customers, 9 products, and 8 sales representatives**.

Because the data is synthetic, I'm not presenting the findings as a real-world business discovery. The point of the project was to practice the full analytical process: starting with a business problem, building and querying a relational database, testing different explanations, validating the results, and finally communicating the findings through a dashboard.

More than anything, this project is meant to show **how I think through a business problem with data**, not just the SQL queries I know how to write.
