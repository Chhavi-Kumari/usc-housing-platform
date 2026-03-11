# usc-housing-platform
A full end-to-end project management case study for a USC mobile application designed to solve three interconnected student pain points: off-campus housing search, roommate matching, and the buying/selling of goods during move-in and move-out. The project went through a formal scope change mid-cycle, adding a transportation/carpooling module - requiring a full OCM plan, revised WBS, updated schedule, and budget reallocation.

**Final projected budget**: $263,984 across personnel, marketing, R&D, and operations.

## The Problem
USC students had no centralized platform to:

* Search for verified off-campus housing listings
* Find compatible roommates within the USC community
* Buy and sell goods during move-in/out transitions
* Navigate campus transportation and carpooling

Students relied on scattered social media groups, unverified listings, and word-of-mouth by creating safety, fraud, and inefficiency risks particularly for incoming and international students.

## App Sections (Product Scope)

| **Section** | **Purpose** | 
| :--- | :--- | 
| Housing & Reviews | Search listings, access peer reviews, submit post-move-in feedback | 
| Roommate Matcher | Match students by preferences via algorithm; in-app messaging | 
| Buying & Selling Goods | Student marketplace for move-in/out items | 
| Transportation (scope change)* | Carpooling listings, parking info, Google Maps live tracking integration |  
| Support Functionality | USC student authentication, USC Systems integration, UI/UX | 

*Not included in prototyping

## Project Methodology

**Agile / Scrum** - Biweekly sprint cycles with continuous feedback incorporation.

The project ran through 7 phases:

| Phase | Duration | Key Activities |
|:---|:---|:---|
| Student & Realtor Surveys | 7 days | Questionnaires to identify housing pain points and realtor requirements |
| Requirement Gathering | Concurrent | Documented detailed app requirements from survey findings |
| Housing Lease Contracts | 23 days | Finalized agreements with 5 pilot realtor partners |
| Hiring & Team Assembly | 14 days | Recruited engineers, UI/UX designer, QA, marketing team |
| Design & Development | 82 days | Full front/back-end build, USC database integration, UI/UX for all sections |
| Testing & QC | 5 days | Bug identification and resolution across devices/platforms |
| Semester 1 Rollout | 179 days | Live monitoring from sign-in through move-in; post-move-in survey |

**Total timeline: 318 days**

## Critical Path

| Task | Duration | Start | Finish |
|:---|:---|:---|:---|
| Student surveys | 7 days | 6 Jan 2025 | 14 Jan 2025 |
| Housing lease contracts | 23 days | 15 Jan 2025 | 17 Feb 2025 |
| Interview & hire engineers | 14 days | 18 Feb 2025 | 7 Mar 2025 |
| Design & development | 82 days | 10 Mar 2025 | 1 Jul 2025 |
| Testing & QC | 5 days | 2 Jul 2025 | 12 Aug 2025 |
| Launch campaign | 8 days | 13 Aug 2025 | 22 Aug 2025 |
| Semester 1 rollout | 179 days | 25 Aug 2025 | 9 Dec 2025 |

## Project Milestones

| Milestone | Description |
|:---|:---|
| M1 | Lease contracts complete with 5 local housing companies |
| M2 | Design and development of app and website complete |
| M3 | App and website deployed and live for student sign-up |
| M4 | First semester trial and post-move-in survey complete |
| M5 *(scope change)* | Scope change communicated to all stakeholders |
| M6 *(scope change)* | Transportation update deployed to app |
| M7 *(scope change)* | Successful implementation verified in production |

## Risk Management

Risks were categorized across 7 dimensions with probability, impact, mitigation, and contingency plans:

| Risk Category | Risk | Probability | Impact | Mitigation |
|:---|:---|:---|:---|:---|
| Technical | Development delays, bugs, incompatibilities | High | High | Agile methodology, continuous testing, cross-platform tools |
| User Adoption | Insufficient engagement, negative feedback | High | Moderate | Beta launch, A/B testing, targeted marketing |
| Financial | Inadequate revenue, budget overruns | Moderate | High | Detailed budgeting, multiple revenue streams |
| Legal & Compliance | Non-compliance with laws, IP conflicts | High | High | Compliance officer, regular legal audits |
| Operational | Project management issues, vendor reliance | Low | Moderate | PM software, clear process documentation |
| Market | Competition, shifts in student housing needs | Low | High | SWOT analysis, unique USC-specific positioning |
| Strategic | Misalignment with USC policies, stakeholder opposition | Moderate | High | Early USC administration engagement |

**Risk monitoring:** Bi-weekly for technical, monthly for adoption/operations, quarterly for financial, semi-annually for legal.

## Scope Change: Transportation Module

Mid-project, the Board of Directors requested a new transportation/carpooling/parking section.

**Formal change management process (ADKAR model):**
1. Upper management meeting to align on scope change requirements
2. Team notification with reiteration of organizational values
3. Updated WBS, project schedule, and budget documentation
4. 2-month development window to hit Fall semester launch
5. Skill-building sessions for engineering team on new module
6. Post-deployment performance monitoring

**Scope change critical path: 54 days** (Jun 29 – Aug 28, 2026)

Key additions: carpooling listings, parking rate info, Google Maps live tracking integration, campus transportation employee consultation.

**Additional cost from scope change: $76,836**

## Project Budget

| Category | Original Budget | Scope Change | Final Total |
|:---|:---|:---|:---|
| Personnel | $156,648 | $70,236 | $226,884 |
| Marketing | $9,000 | $1,000 | $10,000 |
| R&D | $8,300 | $3,300 | $11,600 |
| Other (office, maintenance) | $13,200 | $2,300 | $15,500 |
| **Total** | **$187,148** | **$76,836** | **$263,984** |

Revenue model: Featured placement fees from contracted local housing companies post-launch, supplemented by digital advertising and subleasing fees.

## Team & Org Structure

**Agile Scrum team organized across 4 functions:**

- **Engineering:** Lead Software Engineer, Backend Developer (DB Admin), Frontend Developer, QA Engineer
- **Management:** 5 USC Housing staff members (project coordination, lease signing, deployment)
- **Design:** UI/UX Designer (user journeys, low/high fidelity prototypes, Figma)
- **Marketing:** Marketing Coordinator + USC Student Ambassador (RHA collaboration, on-campus outreach)

**Tech stack:** Java · Spring Boot · MySQL · AWS · HTML/CSS · Jira · Figma

## Organizational Change Management Plan

Change management followed the **ADKAR model** across 3 parallel workstreams:

| Workstream | Duration | Key Activities |
|:---|:---|:---|
| Communications | 14 weeks | Management meetings, town halls, goal-setting, email announcements |
| Stakeholder Engagement | 13 weeks | Internal org assessment, schedule/budget impact analysis, stakeholder meetings |
| Training & Monitoring | 14 weeks | Internal/external skill-building, pilot project, progress reports, 1:1 interviews |

## Prototype Screens

Built in Figma, the interactive prototype covers the core user journey:

| Screen | What It Shows |
|:---|:---|
| Splash / Onboarding | USC ID authentication — trust signal from first tap |
| Home / Search | Verified listing feed with safety badges |
| Landlord Verification | 3-step document + identity check (P0 feature) |
| Listing Detail | Verified landlord card + lease highlights |
| Fraud Report | Structured reporting to close the safety loop |

[▶ Open Interactive Prototype](https://www.figma.com/proto/pyNtaPbq27EZ5rZ4UPuVQc/USC-Housing-App?node-id=1-2&p=f&t=DY7TG45cmEY0ReqV-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2)

## Skills Demonstrated

| Skill | Evidence from Project |
|:---|:---|
| Project Charter | Defined description, goals, scope, challenges, and justification |
| WBS Development | Built two-version WBS (original + post-scope change) with 8 work modules |
| Agile / Scrum | Biweekly sprint system, iterative development, continuous feedback loops |
| Risk Management | 7-category risk register with probability, impact, mitigation, and monitoring tables |
| Stakeholder Management | Board of Directors meetings, 5 realtor partnerships, USC administration engagement |
| Change Management | Full ADKAR-based OCM plan for mid-project scope change |
| Budgeting | Detailed $263,984 budget across personnel, marketing, R&D, and operations |
| Critical Path | Mapped 318-day original critical path + 54-day scope change path |
| Prototyping | End-to-end Figma prototype with interaction flow |







