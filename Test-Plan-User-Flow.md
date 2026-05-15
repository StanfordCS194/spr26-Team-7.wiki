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

A teammate observes and takes notes.

### Capturing Feedback through Google Form

1. Linked Here

**Pros:** Standardized data capture; direct input to your project management system; ability to see patterns if a particular issue ends up with many comments

**Cons:** Requires some Github setup time; slightly higher cognitive load than simple note taking.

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

# Testing Results

Overall, testing strongly validated our assumptions around usability and engagement.

Across our tests:

* Users consistently described the reporting flow as intuitive and fast
* Users strongly responded positively to AI-powered issue classification and summarization
* Users heavily engaged with the dashboard, especially maps and district statistics
* Users appreciated transparency features like timelines, issue tracking, and resolution statistics

However, testing also revealed several areas where users wanted additional clarity, accountability, and transparency.

---

# Key Findings

## Reporting Flow Was Fast and Intuitive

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

## Dashboard Features Drove High Engagement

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

# Pre-Test vs. Post-Test Interpretation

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

# Surprises and Insights

## Existing Civic Reporting Systems Were Viewed Negatively

Before testing, many users described existing civic reporting systems as:

* outdated
* difficult to navigate
* high-friction
* unintuitive

Several users also noted they had never reported a civic issue before because they did not know where or how to report one.

This reinforced our belief that:

> accessibility and awareness are major barriers to civic participation.

---

## Ease of Reporting Improved More Than Trust in Government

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

# What We Did Well

* Built an intuitive and low-friction reporting flow
* Successfully reduced effort through AI-assisted issue classification
* Created a dashboard users actively explored and engaged with
* Included transparency features users consistently valued
* Designed a testing structure that revealed meaningful behavioral patterns and usability insights

---

# What We Would Do Differently Next Time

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

# Actions We Plan to Take

Based on our midpoint review, we plan to prioritize:

## UX Improvements

* smoother map interactions
* improved filter discoverability
* optional guest reporting
* clearer onboarding and instructions
* easier navigation between reports and dashboards

## Transparency Features

* showing duplicate report frequency
* explaining prioritization systems
* surfacing backend workflow information
* improving visibility into issue resolution timelines

## Dashboard Enhancements

* richer charts and visualizations
* district comparisons
* improved trend explanations
* clearer metric labeling and interactions

---

# Conclusions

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
