# 🎄 My 2026 Christmas Workload Report

*A little Christmas, a little family drama, and a lot of data analytics.*

> "I'm never spending Christmas with my family again." 

That was the thought that inspired this project.

## So, what happened?

Picture this: It's Christmas Day. The family is gathered at home, food is being prepared, visitors are arriving, chairs need arranging, drinks need serving, dishes need washing, and somehow, everybody is having a good time.

Well, almost everybody.

In this fictional Christmas gathering, responsibilities were supposed to be shared among 30 family members. But as the day unfolded, the difference between who was assigned a task and who actually did it became a little too interesting.

And then there's Victory.

She's not quite old enough to start ordering the older relatives around, not young enough to disappear and play with the children, and somehow, being a daughter in the host household comes with its own unofficial job description.

Before you know it, she's coordinating, cooking, cleaning, serving and picking up responsibilities that weren't even originally hers.

Rather than just complain about it (okay, maybe a little), I decided to approach the situation the way I know best: **DATA ANALYTICS.**

What started as a fun idea became a small data storytelling project using a fictional Nigerian family Christmas gathering to explore household workload distribution.

## 🎯 What was I trying to find out?

I wanted to answer a few questions:

- Who spent the most time working?
- Who completed the most activities?
- Which activities consumed the most time?
- How much time was spent working compared to leisure?
- How many tasks assigned to other family members were eventually completed by Victory?
- Was the workload actually shared fairly?

Basically, I wanted to see what the numbers would say about the Christmas responsibilities.

## 🛠️ Tools used

- **Microsoft Excel:** Dataset storage and initial inspection.
- **Power BI Desktop:** Data modelling, analysis, visualisation and dashboard development.
- **DAX:** Creating measures to calculate workload metrics and support the analysis.

## 📂 Dataset overview

The project uses a fictional dataset containing 30 family members and 58 activity records.

The Excel workbook contains three sheets:

| Sheet | Description |
|---|---|
| `Family_Members` | Family member details, including names, ages, gender and relationship to Victory. |
| `Activity_Log` | Recorded activities, assigned responsibilities, actual performers, durations and completion status. |
| `Project_Guide` | Project context, field descriptions and suggested analysis questions. |

### Key fields in the activity log

- `Activity_ID`
- `Date`
- `Activity`
- `Category`
- `Activity_Type`
- `Originally_Assigned_To`
- `Actually_Done_By`
- `Duration_Minutes`
- `Status`

The activity records cover different household responsibilities, including cooking, cleaning, errands, serving, setup and coordination, alongside leisure activities.

All activities are set on 25 December 2026.

## 📊 Dashboard overview

I built a one-page interactive Power BI dashboard to bring the findings together.

### KPI cards

The dashboard highlights four key metrics:

1. **Total Work Hours:** Total recorded time spent on household work.
2. **Completed Tasks:** Number of recorded work activities marked as completed.
3. **Victory's Work Hours:** Total recorded work time contributed by Victory.
4. **Tasks Transferred to Victory:** Activities originally assigned to someone else but actually completed by Victory.

### Visualisations

| Visual | What it explores |
|---|---|
| Work Hours by Person | Compares the time contributed by each family member. |
| Work Hours by Category | Shows which household activities consumed the most time. |
| Completed Tasks by Person | Compares the number of completed work activities. |
| Work vs Leisure | Compares recorded work time with leisure time. |
| Originally Assigned vs Actually Done By | Highlights differences between assigned responsibilities and actual performers. |

### Interactive elements

The dashboard includes two slicers:

- **Activity Type**
- **Category**

These allow users to explore the activities and workload distribution from different perspectives.

## Dashboard Preview

Here's a look at the Power BI dashboard built for this project:

![Christmas Workload Analysis Dashboard](<christmas-dashboard.png.png>)

## 🔍 Key Findings

So, what did the data reveal?

Here are some of the interesting findings from the fictional Christmas gathering:

### 1. Victory recorded the highest workload

The Work Hours by Person chart shows Victory significantly ahead of the other family members in recorded work hours.

Apparently, being the daughter of the host household came with a full-time Christmas job description. 😂

### 2. Cooking and cleaning consumed the most time

Looking at the Work Hours by Category chart:

- Cooking accounted for approximately 10 hours.
- Cleaning accounted for approximately 8 hours.
- Errands, serving, setup, hosting and coordination made up the remaining recorded work time.

Cooking and cleaning were the two biggest contributors to the overall workload.

### 3. Work took up more time than leisure

The Work vs Leisure visual showed:

- **Work:** 28.1 hours (62.64%)
- **Leisure:** 16.8 hours (37.36%)

This means recorded work activities accounted for a larger share of the time than leisure activities.

### 4. Nineteen activities originally assigned to others ended up with Victory

The Tasks Transferred to Victory KPI recorded **19 activities** that were originally assigned to other family members but actually completed by Victory.

This was one of the most interesting findings because it highlighted the difference between assigned responsibilities and the person who actually carried them out.

### 5. Forty-five work activities were completed

The dashboard recorded **45 completed work activities** across the family gathering.

The Completed Tasks by Person chart also showed Victory at the top, reinforcing the pattern seen in the work-hours comparison.

### What does all this tell us?

The findings suggest an uneven distribution of household responsibilities within this fictional gathering.

More importantly, they demonstrate why looking at just one metric isn't always enough.

Counting completed activities tells us one thing. Measuring time spent working tells us another. Comparing original assignments with actual performers adds another layer of understanding.

Together, these perspectives provide a more complete picture of how responsibilities were distributed.

## DAX measures

Some of the measures created for this project include:

- `Total Work Hours`
- `Total Leisure Hours`
- `Completed Tasks`
- `Tasks Transferred to Victory`
- `Workload Share`

For example, the **Total Work Hours** measure calculates the total duration of recorded work activities and converts the result from minutes to hours.

```dax
Total Work Hours =
DIVIDE(
    CALCULATE(
        SUM(Activity_Log[Duration_Minutes]),
        Activity_Log[Activity_Type] = "Work"
    ),
    60
)
```

The **Tasks Transferred to Victory** measure counts work activities that were originally assigned to someone else but actually completed by Victory.

These measures help move the analysis beyond simply counting activities to examining how time and responsibilities were distributed.

## 💡 What I learned

This project gave me another opportunity to practise turning raw data into something understandable and meaningful.

A few things I explored and applied:

- Working with related tables in Power BI.
- Creating DAX measures for workload calculations.
- Comparing time-based metrics with activity counts.
- Using different visualisations to communicate findings.
- Designing a one-page interactive dashboard.
- Applying data storytelling to an everyday, relatable situation.

One thing this project reinforced for me is that **the number of tasks completed doesn't always tell the full story.**

Someone could complete fewer activities but spend considerably more time doing them. Similarly, looking at who was assigned a responsibility versus who actually performed it can reveal patterns that a simple task count might miss.

And sometimes, the most interesting questions aren't necessarily about revenue, profit or business performance. They can be about things happening right around us.

## ⚠️ A note about the data

This is a fictional, self-initiated portfolio project created for learning, practice and data storytelling.

All names, ages, family relationships and personal details used in the dataset are fictional. The family members and recorded activities do not represent actual people or observed household events.

The activity durations, assignments and other records were constructed for this project and should not be interpreted as real-world measurements or evidence about any actual family.

## 📁 Project files

- **Dataset:** `Christmas_Workload_Report_Datasets.xlsx`
- **Power BI report:** `Christmas_Workload_Report.pbix`
- **Dashboard preview:** Available in the `Screenshots` folder.

## 👋🏽 A little note before you go

I enjoyed working on this because it allowed me to combine two things I genuinely enjoy: telling stories and working with data.

I'm used to seeing data analytics applied to business questions, but this was a reminder that data can also help us examine ordinary experiences, ask better questions and find interesting patterns in familiar situations.

And yes, the title is dramatic. The data is fictional. But the Christmas workload conversation? I'll leave that one open. 😂

Thanks for stopping by!
