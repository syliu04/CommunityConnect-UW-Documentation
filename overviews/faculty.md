# Conceptual Overview for Faculty

Community Connect UW is a database and management platform that allows UW faculty, staff, students and community partners to connect, organize, and understand impacts of collaboration.

## What can CCUW do?

* It lets **faculty** view engagement hours and reflections for students enrolled in their community-engaged courses.
* It lets **faculty** see organizations UW works with across the tri-campus network.

## Motivation and Context
UW students engage in civic life through courses, student organizations, volunteering, environmental work, democratic participation, and arts and culture. These experiences are often dispersed across departments and do not automatically appear in a single record. **The Civic Health Scorecard** provides a common classification, participation-recording, and reflection framework. **The NextGen Civic Leader Badge** recognizes breadth of engagement alongside sustained commitment.

* **Discoverability:** Make a wide range of civic learning opportunities visible in one university-connected environment.
* **Documentation:** Associate specific activities with participant-submitted Impact records and reflections.
* **Recognition:** Connect eligible actions and point values with progress toward a broader credential.
* **Institutional coordination:** Enable faculty to organize opportunities and review engagement information.

## Parts and Tools

CCUW is integrated with Canvas:

* Faculty can embed rich, interactive links to:
  1. An individual opportunity shared on the spot as new openings arrive.
  2. The full course catalog where students can browse all eligible placements or projects.
  3. A pre-selected shortlist of multiple opportunities grouped together by faculty.
* Faculty can encourage students to take action.
* Faculty can use Canvas shortcuts to dashboards, which facilitates quick check of hours or reflections.
  ![Community Connect UW course dashboard](../images/faculty/Dashboard_pic.png)

  *Figure 1: Example Community Connect UW course dashboard accessed via Canvas, displaying Quick Stats (Students, Impacts, Hours) and course management tools.*
* Faculty can see which partners and opportunities students work with.


Faculty can use standard Canvas items to guide students through the platform and process:

* **Modules** with information about CCUW
* **Assignments** to grade student participation/hours
* **Announcements** to remind students to log hours or reflections

## How Faculty Can Access and Use CCUW

### 1. Browser-based access tailored to course roles

CCUW runs directly in a web browser (and integrates inside Canvas) with no software to install. What appears on screen depends on a user's permissions: while students see tools to browse opportunities and log their hours, faculty receive course-level management access. This provides dedicated controls to share opportunities, review student submissions, and track engagement for a class roster—while keeping administrative settings and student records scoped strictly to the courses they oversee.

### 2. Course activities organized around five civic themes

UW groups civic engagement opportunities into five core areas: Civic Dialogue, Democratic Engagement, Environmental & Land Stewardship, Community Well-Being, and Arts & Culture. Rather than building custom categories from scratch, faculty can use these themes to filter existing campus and partner opportunities, tag course-specific activities, and curate a focused dashboard or Canvas module aligned with a syllabus or program goal. Each action page gives students clear instructions, links, eligibility guidelines, and point values—making it easy to connect coursework with broader campus civic initiatives.

### 3. Reporting and export

Faculty with course-level permissions can view engagement records and export data as CSV files for tracking and grading in tools like Microsoft Excel. When students participate across multiple events, clubs, or partner sites, exported spreadsheets may require some manual review and cross-checking—such as matching logged entries back to specific course assignments or Canvas rosters.

### 4. Connections with Canvas and other campus systems

CCUW runs on the GivePulse platform, which supports integrations with learning management systems like Canvas. While Canvas course integration is available to streamline roster syncing and embedded links, automated connections with other campus databases or badge tracking tools depend on institutional setup and may not be active for every course. Faculty who need a specific integration enabled or verified for their class can coordinate directly with CCUW staff.

## How CCUW Is Structured

| Layer | Primary role | Typical information / interaction |
| :---- | :---- | :---- |
| **GivePulse (vendor platform)** | Hosts underlying application services, data storage, and supported interfaces | Accounts, groups, activities, Impact records, reports; vendor-managed internals |
| **CommunityConnectUW (UW deployment)** | University-wide engagement portal and branded environment | UW-affiliated users, organizations, opportunities, permissions |
| **Civic Health Scorecard (UW configuration)** | Categorizes eligible engagement and records Scorecard activity | Five categories, Civic Actions, point rules, Impact/reflection expectations |
| **NextGen Civic Leader Badge (UW program)** | Recognizes cumulative engagement and sustained leadership | 250 points, 100+ hour Centerpiece Activity, reflection and recognition |

## How Information Flows Through the System

**At a glance:** Discover → Participate → Submit → Verify → Earn Recognition

1. **Discovery (CommunityConnectUW & Scorecard):** A student browses UW’s branded CCUW portal (or an embedded Canvas link) to find a Civic Action organized under one of the five Scorecard categories.
2. **Participation & Submission (Student → CCUW):** After completing the activity, the student logs an Impact record and written reflection directly inside CCUW.
3. **Data Storage & Verification (GivePulse & Course Reviewers):** GivePulse stores the submission in the underlying database, where faculty or community partners can review and verify the entry.
4. **Point Accumulation (Civic Health Scorecard):** Once verified as eligible, the activity contributes its assigned point value toward the student’s cumulative Scorecard total.
5. **Credential Review (NextGen Civic Leader Badge):** When a student reaches 250 Scorecard points, completes a separate 100+ hour Centerpiece Activity, and submits a final reflection, CCUW staff evaluate the full portfolio to award the badge.

**Note:** Individual steps such as activity verification and final badge evaluation require manual review rather than fully automated approval.

## Data Overview & Privacy Considerations

**Key Records Tracked in CCUW**
* **Users:** Profiles for students, faculty, staff, and community partners, each with role-based permissions.
* **Organizations / Groups:** Courses, UW departments, RSOs, and community partners hosting engagement.
* **Events / Opportunities:** Specific service projects, shifts, or course placements available to students.
* **Civic Actions:** Activities organized under UW’s five civic themes, complete with eligibility rules and point values.
* **Impacts, Hours, & Reflections:** Student submissions documenting participation, service hours, and learning reflections.
* **Point Assignments & Badge Progress:** Cumulative Scorecard points and milestones tracked toward credentials like the NextGen Badge.

**Data Visibility & Privacy**

What faculty can view in CCUW—such as student profiles, logged hours, and reflections—depends on their course role and UW privacy settings. Whenever faculty access, export, or share CCUW data (for grading, presentations, or reports), they must protect student privacy by never publishing personally identifying records, private reflections, system credentials, or unverified assumptions about FERPA settings.


## What the System Can and Cannot Do

| Can support | Cannot be assumed to do |
| :---- | :---- |
| **Publish and organize eligible actions and events** | Automatically include every civic experience at UW. |
| **Receive structured participation and reflection records** | Validate every claim or evaluate reflection quality without human review. |
| **Associate pre-set point values with eligible actions** | Treat point totals as a universal measure of civic impact. |
| **Export course engagement records and hours as CSV files** | Deliver ready-to-use spreadsheets—exports still need review for duplicates, missing tags, and formatting differences. |
| **Connect with select campus tools like Canvas to streamline course links and rosters** | Automatically sync with every campus system or external database without prior setup and coordination with CCUW staff. |
| **Support progress toward Badge recognition** | Automatically certify all Centerpiece and reflection criteria without CCUW staff review. |

## Developer and Documentation Use Cases

* **Information architecture:** Map the relationship between GivePulse, CCUW, Scorecard content, and Badge requirements.
* **Interface documentation:** Explain user-visible objects such as Civic Action, event, Impact, and reflection.
* **Integration assessment:** Identify which API or Canvas capabilities exist in vendor documentation and which are actually enabled at UW.
* **Data quality:** Define how to interpret exports and reconcile participant records across actions or course rosters.
* **Accessible content development:** Create consistent, readable HTML-based descriptions and documentation for a diverse student audience.
