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