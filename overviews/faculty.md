# Conceptual Overview for Faculty

<span class="audience">Audience: Faculty, staff, and community partners</span>

Community Connect UW is a database and management platform that allows UW faculty, staff, students and community partners to connect, organize, and understand impacts of collaboration.

## What can CCUW do?

* It lets **faculty** see all student engagement hours and/or reflections.
* It lets **faculty** see organizations UW works with across the tri-campus network.
* It lets **community partners** see student hours, documents and reflections with ability to give feedback.
* It lets **community partners** post opportunities for their courses and beyond (extra-credit, special projects).

## Parts and Tools

CCUW is integrated with Canvas:

* Faculty can embed rich, interactive links to:
  1. Specific opportunities as they come in
  2. A page where students can browse courses
  3. List opportunities for students to browse
* Faculty can encourage students to take action
* Faculty can use Canvas shortcuts to dashboards, which facilitates quick check of hours or reflections.
* Faculty can see which partners and opportunities students work with.

Faculty can use standard Canvas items to guide students through the platform and process:

* **Modules** with information about CCUW
* **Assignments** to grade student participation/ hours
* **Announcements** to remind students to log hours or reflections

## Key Technical Features

### 1. Web-based, role-dependent interface

Students interact with a browser-based interface to view actions and events, record Impacts, and access participation history. Authorized administrators use management and reporting interfaces. The specific controls visible to a person depend on permissions, memberships, and institutional configuration.

### 2. Configurable content and action taxonomy

UW organizes Civic Actions into five categories: Civic Dialogue, Democratic Engagement, Environmental & Land Stewardship, Community Well-Being, and Arts & Culture. These action pages can include eligibility criteria, point values, descriptions, links, and instructions. UW staff customizes content to format portions of content with HTML.

### 3. Reporting and export

Authorized staff can access engagement records and exports such as CSV files for reconciliation and analysis in tools like Microsoft Excel. The exported records may need manual matching and interpretation, especially when students participate across different events or groups.

### 4. Interfaces for integration

GivePulse documents API and integration capabilities alongside potential connections with campus systems. However, publicly documented vendor capabilities do not establish that a specific API endpoint, Canvas synchronization, API credential, or automated Badge integration has been enabled for UW. These require verification with UW’s CCUW administrators and GivePulse.

## Conceptual Architecture

| Layer | Primary role | Typical information / interaction |
| :---- | :---- | :---- |
| GivePulse (vendor platform) | Hosts underlying application services, persistence, and supported interfaces | Accounts, groups, activities, Impact records, reports; vendor-managed internals |
| CommunityConnectUW (UW deployment) | University-wide engagement portal and branded environment | UW-affiliated users, organizations, opportunities, permissions |
| Civic Health Scorecard (UW configuration) | Categorizes eligible engagement and records Scorecard activity | Five categories, Civic Actions, point rules, Impact/reflection expectations |
| NextGen Civic Leader Badge (UW program) | Recognizes cumulative engagement and sustained leadership | 250 points, 100+ hour Centerpiece Activity, reflection and recognition |

Simplified information flow: Student discovers a Civic Action → participates → submits an Impact and reflection → submission is stored within GivePulse/CCUW → qualifying participation contributes to Scorecard progress → UW evaluates overall Badge requirements. This is a conceptual workflow, not a guaranteed fully automatic event pipeline.

## Technical Data Considerations

Useful entities to understand include users, organizations/groups, events/opportunities, Civic Actions, Impacts, hours, reflections, point assignments, and Badge-related progress. These are conceptual data categories. They should not be mistaken for a verified relational schema, table names, or API object definitions.

Data access is role-dependent. Student profile visibility and submitted engagement information may differ by group, event, and institutional privacy settings. Technical documentation should not publish personally identifying records, private reflection text, access tokens, or unverified assumptions about FERPA settings.

## What the System Can and Cannot Do

| Can support | Cannot be assumed to do |
| :---- | :---- |
| Publish and organize eligible actions and events | Automatically include every civic experience at UW |
| Receive structured participation and reflection records | Validate every claim or evaluate reflection quality without human review |
| Associate configured point values with eligible actions | Treat point totals as a universal measure of civic impact |
| Provide administrative reporting and exports | Guarantee clean, duplicate-free datasets without reconciliation |
| Offer vendor-documented APIs and integration options | Give student developers unrestricted API, source-code, or database access |
| Support progress toward Badge recognition | Automatically certify all Centerpiece and reflection criteria without program review |

## Developer and Documentation Use Cases

* **Information architecture:** Map the relationship between GivePulse, CCUW, Scorecard content, and Badge requirements.
* **Interface documentation:** Explain user-visible objects such as Civic Action, event, Impact, and reflection.
* **Integration assessment:** Identify which API or Canvas capabilities exist in vendor documentation and which are actually enabled at UW.
* **Data quality:** Define how to interpret exports and reconcile participant records across actions or course rosters.
* **Accessible content development:** Create consistent, readable HTML-based descriptions and documentation for a diverse student audience.
