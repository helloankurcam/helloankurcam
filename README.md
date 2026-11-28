# Hi, I'm Ankur 

**Research & Data Analyst at the University of Cambridge** · building data platforms, dashboards and automation that replace manual processes in higher education.

I take messy, multi-source operational data, from legacy spreadsheets to live system feeds, and turn it into reliable, automated reporting. My work spans the Microsoft data stack end to end: Fabric lakehouses and SQL at the back, Power Automate pipelines in the middle, and Power BI at the front.

📍 Cambridge, UK · ✉️ ankur11sharma25@gmail.com

---

## 🛠️ Tech stack

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?style=flat)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=microsoftsqlserver&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat&logo=powerautomate&logoColor=white)
![Power Apps](https://img.shields.io/badge/Power%20Apps-742774?style=flat&logo=powerapps&logoColor=white)
![Dataverse](https://img.shields.io/badge/Dataverse-088142?style=flat)
![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?style=flat&logo=microsoftsharepoint&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

**Languages:** DAX · Power Query M · SQL · VBA
**Platforms:** Microsoft Fabric (Lakehouse, SQL database, pipelines) · Power Platform · SharePoint · REST APIs
**Currently:** deepening SQL · Microsoft PL-300 *(target: Jan 2027)*

---

## 📂 Projects at a glance

| # | Project | Stack | Status |
|---|---------|-------|--------|
| 1 | [Handshake migration: data preservation, Fabric lakehouse and 64-dashboard rebuild](#1-handshake-migration-data-preservation-fabric-lakehouse-and-64-dashboard-rebuild) | SQL, Fabric Lakehouse, pipelines, Power BI, DAX | ✅ Done |
| 2 | [Year-on-year reporting framework](#2-year-on-year-reporting-framework) | Power Query, DAX, research methods | 🟡 In progress |
| 3 | [Data and Digital Services request portal](#3-data-and-digital-services-request-portal) | Microsoft Forms, Power Automate, SharePoint, Outlook | ✅ Done |
| 4 | [Operations dashboard for senior executives](#4-operations-dashboard-for-senior-executives) | Power BI, DAX, Power Automate | ✅ Done |
| 5 | [Case management system modernisation](#5-case-management-system-modernisation-access--dataverse) | Dataverse, Power Apps, Access VBA, REST API | 🟡 In progress |
| 6 | [Operational Value Index for UK higher education](#6-operational-value-index-for-uk-higher-education) | Research, risk modelling | 🟡 In progress |

> These are workplace projects. Code and data are internal, so each is shared as a write-up of the problem, approach and outcome, with no confidential data.
>
> **Note:** Process maps are simplified illustrations of each workflow. Snapshots use test data, Microsoft sample data, or recreations of the dashboards built with synthetic (made-up) data, as labelled under each image. No real student, staff or University figures are shown.

---

## 1. Handshake migration: data preservation, Fabric lakehouse and 64-dashboard rebuild

**Problem:** As part of Handshake's global platform migration, the University's historical student data would not carry over to the new platform. Years of records risked being lost, and all **64 Power BI dashboards** the department relies on had to be rebuilt on the new data **within 10 weeks**, with many teams and processes depending on them to keep operations running.

**What I did**
- Preserved the historical Handshake data in a SQL database, rebuilding it as a relational model with the same tables, keys and relationships as the original platform
- Built a Microsoft Fabric Lakehouse that integrates the preserved historical data with the new live Handshake data, and automated the whole pipeline end to end
- Rebuilt all **64 dashboards in 10 weeks** on the integrated data, covering appointments, events, fairs, employers and jobs, labour market information, user feedback, current students and postdoctoral researchers
- Planned the rebuild around dependencies, using a priority-tiered progress register so the dashboards that operations relied on most came first, each tracked through build, review and validation
- Diagnosed and fixed model issues introduced by the new platform, such as inactive relationships and filter directions that left visuals blank
- Resolved identifier mismatches between Handshake's internal IDs and legacy University IDs so demographic and engagement data joined correctly

**Process map**

```mermaid
flowchart LR
    A["Legacy Handshake data"] --> B[("SQL database<br/>relational model")]
    C["New Handshake platform<br/>live data"] --> D["Fabric pipeline<br/>automated"]
    B --> D
    D --> E[("Fabric Lakehouse<br/>historical + live")]
    E --> F["Power BI semantic models<br/>fixed relationships and IDs"]
    F --> G["64 dashboards<br/>rebuilt in priority tiers"]
    G --> H{"Validated against<br/>old version"}
```

**Snapshots**

<img src="images/handshake-sql-database.png" alt="Fabric SQL database preserving historical data (development copy on Microsoft sample data)" width="100%">

*Fabric SQL database, development copy on Microsoft sample data*

<img src="images/synthetic-appointments-yoy.png" alt="Appointments dashboard, recreated with synthetic data" width="100%">

*Appointments: year-on-year summary*

<img src="images/synthetic-fairs.png" alt="Fairs dashboard, recreated with synthetic data" width="100%">

*Fairs: attendee breakdown*

<img src="images/synthetic-events.png" alt="Events dashboard, recreated with synthetic data" width="100%">

*Events: bookings and attendance*

<img src="images/synthetic-employers-jobs.png" alt="Employers and jobs dashboard, recreated with synthetic data" width="100%">

*Employers and jobs*

<img src="images/synthetic-feedback.png" alt="User feedback dashboard, recreated with synthetic data" width="100%">

*User feedback*

*Dashboards from the rebuild, recreated with synthetic (made-up) data. Layouts are simplified and no figures are real.*

**Outcome:** Delivered within the 10-week window. The University kept its full history of careers data in one automated platform alongside live data, and department operations continued without a reporting gap, with every dashboard validated against the old version.
<!-- TODO: add data volume (rows / years preserved), refresh schedule, and who uses the dashboards -->

---

## 2. Year-on-year reporting framework

**Problem:** Comparing several years of Careers Service data was unreliable: field formats had drifted between years, some data streams only existed in recent years, and calendar months don't match how a university runs.

**What I did**
- Started with consultation with frontline teams to understand how data was recorded before writing any code (qualitative before quantitative)
- Classified STEM vs non-STEM at school level rather than course level, trading minor precision for a stable, consistent baseline
- Excluded data streams that would distort comparisons, such as categories only tracked in recent years or already reported elsewhere
- Handled schema drift with an upstream append in Power Query, so historical files pass through the same cleaning steps as current ones
- Built an academic-day index (1 October to 30 September) in DAX so each term is compared with the same point in previous years

**Process map**

```mermaid
flowchart LR
    A["Consult frontline teams<br/>on how data is recorded"] --> B["Historical and current files"]
    B --> C["Power Query<br/>upstream append + cleaning"]
    C --> D["Classify STEM at school level<br/>exclude distorting streams"]
    D --> E["DAX academic-day index<br/>1 Oct to 30 Sep"]
    E --> F["Like-for-like<br/>year-on-year reporting"]
```

**Snapshot**

<img src="images/synthetic-appointments-cumulative.png" alt="Cumulative appointments by academic day, recreated with synthetic data" width="100%">

*Academic-day index: each year compared at the same point in the academic year*

<img src="images/synthetic-yoy-stem.png" alt="STEM vs non-STEM year-on-year view, recreated with synthetic data" width="100%">

*STEM vs non-STEM comparison at the same academic day*

*Recreated with synthetic (made-up) data; no figures are real.*

**Outcome:** Like-for-like year-on-year trends that leadership can trust across terms and years.

---

## 3. Data and Digital Services request portal

**Problem:** Requests to the team arrived by scattered emails, with attachments landing in personal inboxes and OneDrive.

**What I did**
- Built a Microsoft Forms intake with Power Automate flows triggered from the team's shared mailbox
- Created a unique SharePoint folder for every new request automatically
- Moved form attachments from OneDrive into the matching request folder (parsing the form's file JSON) and archived each request email as HTML
- Sent confirmation emails from the shared mailbox, so replies return to the team rather than to individuals
- Matched follow-up emails to their request by tracking ID, using a trigger condition that scales to any number of requests

**Process map**

```mermaid
flowchart LR
    A["Microsoft Forms<br/>request"] --> B["Power Automate<br/>shared mailbox trigger"]
    B --> C["SharePoint folder<br/>with tracking ID"]
    B --> D["Attachments moved<br/>from OneDrive"]
    B --> E["Request email<br/>archived as HTML"]
    B --> F["Confirmation email<br/>from shared mailbox"]
    G["Follow-up emails"] -->|matched by tracking ID| C
```

**Snapshot**

<img src="images/request-portal-flow.png" alt="Power Automate request portal flow" width="45%">

*The Power Automate flow behind the portal*

**Outcome:** Every request gets an ID, a folder and a confirmation, with no manual filing.

---

## 4. Operations dashboard for senior executives

**Problem:** Senior executives had no transparent view of the team's request volumes, status or workload to base decisions on.

**What I did**
- Built a Power BI dashboard on the portal's data: total requests, completed vs in-progress KPIs, status breakdown, monthly trends and workload by team member
- Locked headline KPIs with edit interactions so totals stay consistent while other visuals cross-filter
- Added estimated vs actual time tracking, with variance measures in DAX to support capacity planning

**Process map**

```mermaid
flowchart LR
    A["Request portal data"] --> B["Power BI data model"]
    B --> C["KPIs: total, completed,<br/>in progress"]
    B --> D["Status, monthly trends,<br/>workload by person"]
    B --> E["Estimated vs actual time<br/>DAX variance"]
    C --> F["Senior executives"]
    D --> F
    E --> F
```

**Snapshot**

<img src="images/synthetic-operations-dashboard.png" alt="Executive dashboard, recreated with synthetic data" width="100%">

*Executive dashboard, recreated with synthetic data; requester names are placeholders*

**Outcome:** Senior executives now have live, transparent insight into demand, delivery and capacity, which they use to inform decisions.
<!-- TODO: add requests tracked to date, or an example decision the dashboard informed -->

---

## 5. Case management system modernisation (Access → Dataverse)

**Problem:** A university casework team had run case management on the same legacy setup for about 10 years: survey forms, a Microsoft Access database, per-case SharePoint folders and mail-merge letters. Data was duplicated across tools, ten intake forms each had different structures, and the database suffered file-locking with multiple users. Moving to a modern platform meant carrying a decade of case history with it.

**What I did**
- Led a review of the end-to-end process and mapped every data source and hand-off
- Wrote a VBA routine in Access that calls the survey platform's REST API on demand, as a workaround while premium connectors were unavailable
- Identified that student-record data and survey submissions shared no common key, and agreed a single identifier to link them
- Proposed moving to Dataverse; set up a Dev environment and am building a model-driven app with automated survey intake
- Designing a database to hold 10 years of legacy case data in the new structure, so historical cases stay searchable and reportable alongside new ones
- Scoped a phased pilot: internal cases first, external cases once the system is stable

**Process map**

```mermaid
flowchart LR
    subgraph Before["Legacy setup, about 10 years"]
        A1["10 survey intake forms"] --> A2[("Access database")]
        A2 --> A3["SharePoint folder per case"]
        A2 --> A4["Mail-merge letters"]
    end
    subgraph After["New platform, in progress"]
        B1["Survey intake<br/>automated"] --> B2[("Dataverse<br/>single linking key")]
        B3[("Legacy case archive")] --> B2
        B2 --> B4["Model-driven Power App"]
        B2 --> B5["Reporting"]
    end
    Before -.->|migration| After
```

**Snapshots**

<img src="images/oscca-case-app.png" alt="Model-driven Power App case overview (test data)" width="100%">

*Model-driven Power App: case overview (pilot, test data)*

<img src="images/oscca-case-dashboard.png" alt="Power BI case dashboard (test data)" width="100%">

*Power BI caseload dashboard (pilot, test data)*

<img src="images/oscca-lakehouse.png" alt="Fabric Lakehouse case tables (test data)" width="100%">

*Fabric Lakehouse holding the case tables (pilot, test data)*

**Outcome:** The head of department approved the move to Dataverse, replacing a system in use for a decade. The prototype, legacy data migration and a testing-and-recommendation paper are in progress.

---

## 6. Operational Value Index for UK higher education

**Idea:** A research paper proposing an Operational Value Index (OVI), a tool to help UK universities understand how to manage risk to their operations over the coming years.

**Status:** Scoping the literature review and refining the concept.

---

##  Next up

- **Public-data SQL project:** a modelled SQL database on HESA open data, with analytical queries, published here with full code

---

## Get in touch

Open to **BI Developer, Analytics Engineer, Data Engineer, Systems and Data Analyst and Data Scientist** roles in the UK. The best way to reach me is by email at **ankur11sharma25@gmail.com**.
