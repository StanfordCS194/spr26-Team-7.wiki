<h1 align="center">Hi, we are team Senior Home 👴👵</h1>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4756d38f-ca97-4a56-835a-112474a3c319" width="200"/>
</p>

Team Theme Song: https://youtu.be/oB9JIz72BoM?si=nBQypf0LfujHviHw

# Synopsis
CityFix is a mobile app that lets users report civic issues (e.g. potholes, broken streetlights, or illegal dumping) by simply taking a photo. The app automatically identifies the problem, captures the location, and routes the report to the right government agency. No forms, no figuring out which department to contact.

Every report moves through visible status stages so users know what's happening with their submission, with estimated resolution times based on years of historical city data. Reports also feed into a public dashboard that tracks what's been reported, how often, and where. This gives residents, community organizers, and local officials a shared view of what's happening, making it easier to spot patterns, prioritize resources, and push for accountability.


# PRD 
Here is the [link](https://docs.google.com/document/d/12odjIfB2htaujJZMObRc7f98BfSuHXb10A2OAF-VUy4/edit) to our PRD.

# Group Notes
Here is the [link](https://docs.google.com/document/d/1kdrt_feEBBkGkU8C-Z-rk3eWLMQOULxt6Cc89Z3gdps/edit) to our group notes, which document our ideation process, design decisions, and task management throughout the project. 

# App Architecture 
Here is the [link](https://docs.google.com/document/d/1hmlkcg4-j1QtnTe-JQteNt3Q4pycWeYfffrHzfJhVrk/edit?usp=sharing) to our app architecture, covering the full system design including data sources, backend infrastructure, ML pipeline, status tracking, and frontend flow.

# Customer Discovery 
Here is the [link](https://docs.google.com/document/d/1C1mx_Q57fIRwdp0A1P8TO52pOV8s8_JgAoyoi4t9294/edit?usp=sharing) to our Customer Discovery Summary and interview specifics.

## Target Audience
Our target audience includes residents aged 23-45 of urban cities in the bay, specifically targeting San Jose. This age range includes working professionals, homeowners, and commuters who regularly interact with city infrastructures and are most likely to notice issues like potholes, illegal dumping, abandoned vehicles, and more. Additionally, they are in an age range that often relies on smartphones and may appreciate a mobile tool.  

San Jose is the largest city in Northern California with nearly 1 million residents ([Data Commons](https://datacommons.org/ranking/Count_Person/City/geoId/06)) and its top city priorities indicate a desire for improved civic features, including safer communities and cleaning neighborhoods ([San Jose Website](https://www.sanjoseca.gov/your-government/departments-offices/office-of-the-city-manager/city-council-focus-areas)). San Jose also has existing reporting abilities (including the 311 app), but current solutions experience unintuitive UI, confusing issue categories, and long forms.  

Additionally, we initially began broader with our interviews, talking to three users who were not residents of San Jose and instead lived in more suburban parts of the bay (e.g. Palo Alto, Pleasanton, Dublin, etc.). Talking to them, we found that they often have little use for reporting city issues, and city departments were much more responsive/quick to respond to issues than in larger cities.

We became an expert on our target audience through 15 interviews, with 3 including members of our non-target population and 12 being with residents of San Jose and San Francisco. This mix allowed us to compare needs and pain points across different city settings and validate the needs of residents of dense urban areas.  

Interviews were structured around 3 main areas, including: 
Experiences with civic issue reporting as a whole. We found our target users didn’t know how to report problems when they found them and were unaware of how to file complaints, which departments handled issues, and that you could report issues at all. Most notably, however, there is an issue with low civil engagement where users don’t care to report issues at all—”I just notice it and go ‘Oh!’ But I don’t have the power to do anything.”  

Experience with existing systems. We inquired about their experience with platforms like San Jose 311, with users describing the current structure as understandable, but difficult to find and annoying to operate when specifying necessary information like issue category and location.  

Reactions to our proposed system. By walking users through the concept, we observed which features resonated best and what participants valued most in a reporting system. Participants appreciated the few steps needed to submit a report and the clear UI available through an easily accessible mobile app.  

Speaking with members of our non-target users also helped us eliminate suburban regions from our area of focus. Suburban residents reported fewer civic issues and found local governments much more responsive and accountable when resolving reported issues. As such, urban residents both have a higher volume of issues and a higher incentive to report problems.  

## Prototype
Here is the [link](https://floor-cork-73394307.figma.site) to the prototype we used for Demo Day 1.

## Data Collection
| Name | Interviewer | Key Insight | Ease (1–7) | Use Likelihood (1–7) | 311 Likelihood (1–7) | Clicks |
|------|------------|------------|------------|---------------------|---------------------|--------|
| Patrick | Lauren | Frustrated by too many steps, logins, and time required in current systems | 5 | 3 | 2 | 4 |
| Won | Lauren | Found UI very easy; wants case reopening, sharing, and safeguards against abuse | 7 | 7 | 4 | 4 |
| Ally | Lauren | Doesn’t feel empowered to report issues despite noticing them often | 7 | 6 | 1 | 6 |
| Alex | Lianne | Values speed and simplicity; needs trust in follow-up to increase usage | 6 | 6 | 4 | 4 |
| Subin | Lianne | Avoids reporting due to confusion and language barriers; prefers guided tools | 5 | 6 | 3 | 5 |
| Daniel | Lianne | Strong fit; values fast, mobile workflow but wants better tracking updates | 7 | 7 | 6 | 3 |
| Ini | Zion | UI approachable but confusing; unclear flow reduces likelihood of use | — | — | — | — |
| Marckwin | Zion | Navigation confusing; suggests onboarding/intro to explain system | — | — | — | — |
| Shalom | Zion | Sees potential but lacks motivation; wants summary/dashboard view | — | — | — | — |
| Jonathan | Elijah | Faster than 311 but still low motivation; suggests gamification | 6 | 5 | 3 | 4 |
| Kaden | Elijah | Aware of issues but hesitant to report; ease doesn’t guarantee usage | 5 | 3 | 3 | 4 |
| Anker | Elijah | Rarely encounters issues; no strong need for product | 5 | 1 | 1 | 5 |
| Connor | Gwen | Needs proof of government follow-through to feel motivated | 5 | 3* | 1 | 4 |
| Cassandra | Gwen | Wants feedback + accountability; frustrated by lack of resolution | 6 | 5 | 4 | 5 |
| Wendy | Gwen | Finds improvement over 311 marginal; wants transparency in response times | 4 | 3 | 5 | 4 |


# Our Team

| Member | Skills | Personal Traits | Desired Growth | Weaknesses |
|---|---|---|---|---|
| <img src="https://github.com/user-attachments/assets/56489604-bbbe-4dda-a426-981274ae4aaf" width="100"/> **Lianne Cha** | AI/ML, NLP, full-stack mobile & web development (React Native) | Disciplined, flexible, loves learning | To gain deeper technical experience by building more complex, AI-driven end-to-end systems | Needs a big-picture plan before working |
| <img src="https://github.com/user-attachments/assets/1027ec37-a2c5-4cd2-bff7-a5fbd91eec31" width="100"/> **Lauren Yu** | User testing, aesthetics & design, statistical analysis | Detail-oriented, plans ahead, thorough note-taker | Completing MVP and rolling out a polished, scalable app | Can get overly focused on small details; relies on notes to stay organized |
| <img src="https://github.com/user-attachments/assets/aa1b80a9-43c8-47aa-87d8-c5a59b311484" width="100"/> **Elijah Song** | AI/ML, backend systems, NLP | Works in focused bursts with rest in between | Building a full-stack application end-to-end; improving frontend skills | Needs to prioritize tasks more effectively |
| <img src="https://github.com/user-attachments/assets/948beb74-dad9-4ccf-8fdd-4324a1b84c9a" width="100"/> **Zion Asemota** | UI/UX design, full-stack development, unit testing, mobile app development (React Native & Swift) | Disciplined, strong prioritization skills | Building a well-rounded application that meets project goals | Can get overwhelmed under chaotic or high-stress conditions |
| <img src="https://github.com/user-attachments/assets/f43cd833-2069-4b52-aa93-48f1c6de2880" width="100"/> **Gwendolyn Liu** | Game design, user testing, app development, VR/AR design | Creative, spontaneous, open to challenges | Building an application from start to finish | Needs improvement in task prioritization and time management |