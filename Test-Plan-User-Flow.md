# Test Plan/User Flow

## Welcome & Orientation

“Thank you for taking the time to test CityFix! CityFix is a mobile app that makes it easy for San Jose residents to report local infrastructure issues — potholes, broken streetlights, illegal dumping, and more. Instead of navigating government websites, you take a photo and the app handles the rest: classifying the issue, capturing location, and routing it to the right city department. The app also has a neighborhood dashboard where you can see what issues exist in your area and whether they're getting resolved.”

---

## Setup

- **App access:** Testers open Expo Go on the test iPhones to load the latest development build.
- **Test images:** A folder of 6 sample photos (pothole, graffiti, broken light, illegal dumping, damaged sidewalk, damaged road) is saved in the photo library for the test version, the tester can choose which one to “report”
- The backend is loaded with San Jose 311 historical data (2017–2025), so the dashboard is populated with past reports, resolution stats, and trends. There are also ~12 sample reports already in the system across categories, so testers can experience status tracking, the follow feature, and a populated dashboard from the start.

---

## Test Structure

This test plan is built around two core product assumptions from our PRD:

1. The report flow is fast enough that people will actually use it.
2. The dashboard builds trust and drives engagement.

Therefore, each tester is assigned one of three paths.

### Path A — Report → Dashboard

> “Start by reporting an issue. Pick a photo from the sample images, and submit it. Once you're done, head to the Dashboard and explore what's happening in the neighborhood.”

### Path B — Dashboard → Report

> “Start by exploring the Dashboard — look at the map, the stats, whatever catches your eye. Then try reporting an issue yourself.”

### Path C — Dashboard Only

> “Imagine you just moved here and you're curious about the neighborhood. Explore the Dashboard — you don't need to report anything, just poke around.”

Path A tests whether someone who has already reported feels validated by the dashboard. Path B tests whether seeing resolution data first builds the confidence to report. Path C tests whether the dashboard engages people who have no reporting intent at all.

During the report flow (Paths A and B): The observer notes whether the tester can get from photo to submission without getting stuck or feeling lost.

During dashboard exploration (all paths): The observer notes what the tester looks at and for how long. Do they engage with the map, the top issues, the district stats, the trends? Do they tap into individual reports and check status timelines? Do they try filters or switch districts? How long before they lose interest?

For Path B and C: Does anything on the dashboard make the tester want to report something, even though they weren't primed to? Does seeing resolution data change their attitude?

### Debrief Questions

1. Ask before and after they test:
   - On a range of 1–5, how confident are you in your city government’s capability in fixing civic issues (e.g. potholes, broken streetlights, etc.)?  
     (1 being least, 5 being most confident)

2. Was there any point where you felt confused or didn't know what to do?

3. Based on what you saw on the dashboard, do you get a sense of whether the city actually fixes reported issues?

4. Would you use this app to report a real issue in your neighborhood? Why or why not?

5. Is the dashboard something you'd come back to check, even if you had nothing to report?

---

## Feedback Mechanism

Feedback was gathered through:
###1. Google Form Surveys (Before and After Testing)
[Linked here](https://docs.google.com/forms/d/15d_S9mTnVdEYbkoDuACHoqpwPUd9VjH0zzCPD_GLuzE/edit#responses)
This form consists of a section to be filled out before testing, to establish takeaways about the existing 311 system, and a section following testing, to gauge how effectively our system improves upon the old. 

###2. Verbal Feedback During Testing
We want to get users' immediate takeaways and thought processes as they tried the product for the first time. This helps us get their gut instincts on flow/next steps, as well as more unfiltered reactions to components like the UI and dashboard.

###3. Observational Notes and Quantitative Measurement
As each tester interacts with the app, a member of our team will watch them to note areas where they return to prior screens (demonstrating unclear flows) and count how many taps they need to complete our reporting flow.


---

## Decide When/If to Intervene

In the initial stage of testing, we will allow them to ask questions, but we generally will not answer them. Instead, we will write down the questions that people ask to gather valuable information about what is confusing/unclear about our app/flow.

### When We Will Intervene

1. If it takes more than 5 clicks from the dashboard to report or vice versa, or if a user ends up on the same screen without advancing more than twice, we will intervene and help the user select the correct user interaction; we’ll also take note of this if it happens.

---

## Pre-baked Workflow

We choose not to have a pre-baked workflow. Our rationale is that our app should be relatively simple and self-explanatory to use, and if users find that our user flow is not simple enough to get started without separate instructions, then our user flow can likely be streamlined and simplified.

For the final product we plan on having an in-app tutorial, however.


You can append this section directly to the end of your current markdown document:

---

# Midpoint Review Results & Reflections (After Demo Day #2 - Wednesday, May 13th)

## Goals and Expected Outcomes

Our primary goals during testing were to:

* Evaluate whether users could complete the reporting flow quickly and without assistance
* Discover hidden bugs or flows that need more fleshing-out
* Determine whether the dashboard increases user trust in civic issue resolution
* Observe which dashboard features users found most engaging or useful
* Understand whether transparency and issue tracking would motivate future civic engagement

We expected users to:

* Successfully complete the reporting flow with a small number of clicks
* Understand how to navigate the dashboard independently
* Feel more optimistic about their city government's capacity to resolve civic issues after using the app

---

## Testing Results

Overall, testing strongly validated our assumptions around usability and engagement.

Across our tests:

* Users consistently described the reporting flow as intuitive and fast
* Users strongly responded positively to AI-powered issue classification and summarization
* Users heavily engaged with the dashboard, especially maps and district statistics
* Users appreciated transparency features like timelines, issue tracking, and resolution statistics

However, testing also revealed several areas of confusion and friction.

* Several users experienced confusion around dashboard interactions and toggles. One tester noted they were “a bit confused about what happens when clicking on the map,” while another “didn’t realize ‘by issue type’ is changeable through the toggle.”

* Users wanted greater transparency into how civic issues are handled after submission. One tester questioned “how the app prioritizes certain issues,” while another noted they were “still a bit unclear how the issues are actually being solved.”

* Multiple users expected richer interactions and navigation features, such as clickable report histories, district comparisons, and additional filtering tools. Users also requested “more filter options,” “ability to compare two districts,” and easier access to their own submitted reports.

---

## Key Findings

### 1. Reporting Flow Was Fast and Intuitive

Form results:

<img width="649" height="256" alt="image" src="https://github.com/user-attachments/assets/27b56896-26ea-4757-8b9a-88343d9270ea" />

<img width="546" height="235" alt="Screenshot 2026-05-15 at 11 35 32 AM" src="https://github.com/user-attachments/assets/efb4cb95-3f4d-4bfc-aa6d-d73756191b35" />


Users were generally able to complete the reporting flow quickly:

* Most testers completed the report flow within 4–5 clicks
* Very few users became stuck or required intervention

Feedback included:

* “Very intuitive workflow”
* “Fast and easy to use”
* “Simple process”

The AI-generated summaries and issue classification features were especially well received because they reduced manual effort while still allowing users to edit or override information if necessary.

This strongly validated our first product assumption:

> The report flow is fast enough that people would realistically use it.

---

### 2. Dashboard Boosted Optimism and Engagement

<img width="580" height="250" alt="Screenshot 2026-05-15 at 11 36 15 AM" src="https://github.com/user-attachments/assets/864ba2b0-9e2a-4f39-8a5c-f901cd35e733" />

<img width="546" height="235" alt="Screenshot 2026-05-15 at 11 35 32 AM" src="https://github.com/user-attachments/assets/efb4cb95-3f4d-4bfc-aa6d-d73756191b35" />

Users spent significant time:

* exploring issue maps
* checking district statistics
* reviewing timelines and resolution rates
* comparing neighborhood data

The map was consistently one of the most compelling features. Users appreciated being able to spatially visualize civic issues across the city rather than viewing reporting as an isolated process.

Users also responded positively to:

* resolution timelines
* average resolution times
* issue categorization
* district-level trends

This validated our second assumption:

> Transparency and neighborhood-level data increase engagement and trust.

---

## Pre-Test vs. Post-Test Interpretation

An important distinction in our testing process was that:

* the survey questions *before*
  **“How easy was it to understand what to do throughout the experience? (1-Easy to 7-Very Difficult)”**
  were asked *before users interacted with our app*, and focused on:

  * prior perceptions of city reporting systems
  * familiarity with civic reporting
  * trust in local government responsiveness

* the questions *after* that point were asked *after users completed the experience*, and focused on:

  * usability
  * intuitiveness
  * engagement
  * trust
  * future likelihood of use

This allowed us to compare users’ initial assumptions about civic reporting with their actual experience using CityFix.

---

## Insights

### 1. Existing Civic Reporting Systems Were Viewed Negatively

Before testing, many users described existing civic reporting systems as:

* outdated
* difficult to navigate
* high-friction
* unintuitive

Several users also noted they had never reported a civic issue before because they did not know where or how to report one.

This reinforced our belief that:

> accessibility and awareness are major barriers to civic participation.

---

### 2. Ease of Reporting Improved More Than Trust in Government

One of the most important findings was that users clearly distinguished between:

* trusting the app itself
* trusting the city government

Even users who enjoyed the app experience still expressed skepticism about whether cities would actually resolve reported issues.

For example, users noted:

* they were still unsure how responsive local government would be
* they wanted more visibility into prioritization and resolution processes
* they wanted clearer evidence that reporting leads to action

However, some users *did* report increased confidence after interacting with resolution statistics and transparency features.

This suggests that:

> usability alone is not enough to build civic trust — users also need accountability and visibility into outcomes.

---

## What We Did Well

* Built an intuitive and low-friction reporting flow
* Successfully reduced effort through AI-assisted issue classification
* Created a dashboard users actively explored and engaged with
* Included transparency features users consistently valued
* Designed a testing structure that revealed meaningful behavioral patterns and usability insights

---

## What We Would Do Differently Next Time

In future testing iterations, we would:

* Include clearer onboarding and contextual explanations
* Better explain district systems and issue routing workflows
* Expand dashboard visualizations with more charts and comparisons
* Add stronger explanations around prioritization and issue resolution
* Recruit a broader variety of testers across different levels of civic engagement

We would also like to test:

* longer-term engagement behavior
* repeat dashboard usage
* real-world reporting scenarios outside of guided testing

---

## Needed Changes

Based on our midpoint review, we plan to prioritize:

### UX Improvements

* smoother map interactions
* improved filter discoverability
* optional guest reporting
* clearer onboarding and instructions
* easier navigation between reports and dashboards

### Transparency Features

* showing duplicate report frequency
* explaining prioritization systems
* surfacing backend workflow information
* improving visibility into issue resolution timelines

### Dashboard Enhancements

* richer charts and visualizations
* district comparisons
* improved trend explanations
* clearer metric labeling and interactions

---

## Conclusions

The midpoint review strongly validated the usability and engagement potential of CityFix.

The reporting flow successfully reduced friction compared to existing civic reporting systems, and users consistently found the experience intuitive and approachable.

At the same time, our testing revealed that civic trust is a deeper challenge than usability alone can solve. Users want:

* visibility,
* accountability,
* transparency,
* and evidence that reporting leads to real outcomes.

These findings will directly shape the next iteration of CityFix as we continue developing the platform into both:

1. a simplified reporting tool, and
2. a neighborhood transparency and civic engagement platform.


---

# EXTRA: Full feedback

| User Beliefs Before Testing | Ratings / Evidence Before Testing | User Beliefs After Testing | Ratings / Evidence After Testing |
|---|---|---|---|
| Civic reporting systems are confusing and difficult to use. | Multiple users described existing systems as “outdated,” “high-friction,” or difficult to navigate in pre-test responses. | Reporting civic issues can actually be fast and intuitive. | Users rated the experience highly intuitive (6–7/7). Most users completed reporting in only 4–5 clicks. |
| Reporting an issue probably takes too much effort to be worth it. | Several users reported never submitting a civic issue before because they did not know where to report or assumed it would be inconvenient. | The reporting flow felt simple and low-effort. | Comments included “Very intuitive workflow,” “simple process,” and “fast and easy to use.” |
| Existing systems like 311 feel cumbersome or outdated. | Common pre-test sentiments included confusion around existing city reporting tools. | CityFix felt modern and streamlined. | Users positively highlighted AI-generated summaries, issue classification, and dashboard integration. |
| Local governments may not be responsive to civic issues. | Initial confidence in government responsiveness was generally low: most testers rated confidence at **3/7** before testing. | Some users became more optimistic after seeing transparency features. | Confidence ratings changed from: Tester 1: **3 → 6**, Tester 2: **3 → 3**, Tester 3: **3 → 5**. |
| Civic reporting feels disconnected from visible outcomes. | Users initially lacked visibility into what happens after reports are submitted. | Users appreciated issue tracking and transparency. | Positive reactions to timelines, resolution statistics, and district-level trends. |
| Civic issue data is difficult to access or understand. | Users were generally unfamiliar with district-level civic data before testing. | Visualizations made issue data feel understandable and engaging. | Multiple users highlighted the map as the most compelling feature and spent significant time exploring district statistics. |
| Users may not revisit a civic reporting platform after submitting an issue. | Before testing, users viewed civic reporting primarily as a one-time task. | Some users expressed interest in returning to the dashboard even without reporting an issue. | Users explored trends, maps, issue categories, and district comparisons beyond prompted tasks. |
| AI-assisted reporting might feel inaccurate or uncontrollable. | We anticipated possible skepticism toward automated issue classification. | Users generally trusted the AI assistance because edits and overrides were possible. | Multiple users specifically praised the AI summary + optional override functionality. |
| Minimal onboarding would likely be sufficient. | We intentionally avoided a pre-baked workflow to test intuitiveness. | The app was largely self-explanatory, but users still wanted more contextual explanations. | Users requested more information about districts, prioritization systems, and backend workflows. |
| Users would mainly focus on completing their assigned task. | Testing paths focused users on either reporting or dashboard exploration. | Users often explored additional features beyond their assigned flow. | Many users independently interacted with maps, trends, district filters, and issue histories. |

# Quantitative Testing Results

## Government Confidence Ratings (Before vs After Testing)

| Tester | Confidence Before Testing | Confidence After Testing | Change |
|---|---|---|---|
| Tester 1 | 3 | 6 | +3 |
| Tester 2 | 3 | 3 | 0 |
| Tester 3 | 3 | 5 | +2 |

---

## Reporting Flow Efficiency

| Tester | Number of Clicks to Complete Reporting Flow |
|---|---|
| Tester 1 | 4 |
| Tester 2 | 5 |
| Tester 3 | 4 |

### Average Click Count

| Metric | Value |
|---|---|
| Average Number of Clicks | 4.33 |
| Minimum Click Count | 4 |
| Maximum Click Count | 5 |

---

## Usability / Intuitiveness Ratings

| Tester | Ease / Intuitiveness Rating |
|---|---|
| Tester 1 | 6 / 7 |
| Tester 2 | 7 / 7 |
| Tester 3 | 6 / 7 |

### Average Intuitiveness Rating

| Metric | Value |
|---|---|
| Average Rating | 6.33 / 7 |

---

## Intervention / Confusion Metrics

| Metric | Result |
|---|---|
| Users Requiring Intervention | 0 |
| Users Unable to Complete Flow | 0 |
| Users Reporting Confusion with Dashboard Toggles / Maps | 2 |
| Users Requesting Additional Transparency / Context | 3 |

---

## Feature Engagement Mentions

| Feature Mentioned Positively | Number of Testers |
|---|---|
| Map / District Visualization | 3 |
| AI Summary / Classification | 2 |
| Resolution Timelines | 2 |
| District Statistics | 2 |
| Dashboard Exploration Overall | 3 |
