# High-Level Analysis

## High-Level Context Diagram

![High-Level Context Diagram](https://raw.githubusercontent.com/gcivil-nyu-org/team4-mon-spring26/develop/assets/wiki.png)

**TenantGuard NYC** is an ML-powered web application that helps prospective and current tenants in New York City evaluate building safety by aggregating and scoring public housing data. The platform ingests violations, complaints, and registration data from NYC Open Data (HPD / 311) on a weekly batch basis, computes area-based risk and safety scores, and surfaces this information through an interactive city heatmap, building profiles, and community discussions.

---

## User Personas

### Prospective Tenant / Public User

Prospective tenants are individuals who are searching for housing in New York City and want to make informed decisions about the safety and livability of potential buildings and neighborhoods. These users do not need an account to access core features of the platform.

A prospective tenant can:

- **Search & Browse the City Heatmap** -- Explore an interactive map of NYC that visually highlights areas by risk level, allowing users to quickly identify safer neighborhoods.
- **View Building Profile & Risk Score** -- Access detailed profiles for individual buildings, including an ML-generated risk score derived from historical HPD violations, 311 complaints, and registration data.
- **Read Neighborhood / Building Discussions** -- Browse community-driven discussion threads tied to specific neighborhoods or buildings to learn from the experiences of current and past tenants.
- **Subscribe to Risk-Change Alerts (Area-based)** -- Sign up for notifications when the risk score of a specific area or building changes significantly, enabling proactive awareness of deteriorating or improving conditions.
- **View Landlord Portfolio** -- Examine a landlord's full portfolio of properties along with aggregated risk scores and violation histories, helping tenants assess whether a landlord has a pattern of neglect.

### Verified Tenant

Verified tenants are current or former NYC tenants who have authenticated their identity on the platform. They have all the capabilities of a prospective tenant, plus additional community participation features that help build a trusted, tenant-driven knowledge base.

A verified tenant can do everything a prospective tenant can, plus:

- **Post / Report Posts (or Users) in Neighbourhood Community** -- Create new discussion posts in neighborhood-level community forums to share experiences, ask questions, or warn other tenants about building issues. Verified tenants can also report posts or users that violate community guidelines.
- **Upvote / Downvote Posts** -- Vote on community posts to surface the most helpful and relevant content, ensuring high-quality information rises to the top.

### Administrator

Administrators are platform moderators responsible for maintaining the integrity and safety of the community. They ensure that community discussions remain constructive and that user permissions are properly managed.

An administrator can:

- **Moderate Flagged Posts (or Users)** -- Review posts and user accounts that have been flagged/reported by verified tenants. Administrators can remove inappropriate content, issue warnings, or take disciplinary action against users who repeatedly violate community guidelines.
- **Manage Users & Permissions** -- Oversee user accounts, verify tenant status, adjust user roles and permissions, and handle account-related issues such as bans or suspensions.

---

## Data Pipeline

The platform integrates with **NYC Open Data** sources, specifically HPD (Department of Housing Preservation and Development) and 311 service request data. The ingestion pipeline operates as follows:

- **Source**: NYC Open Data APIs (HPD violations, 311 complaints, building registrations)
- **Frequency**: Weekly batch ingestion
- **Processing**: Area-based segregation of data and calculation of change in safety scores based on previous metrics
- **Output**: Up-to-date building risk scores, neighborhood safety ratings, and landlord portfolio assessments

---

## Epics

### Data Ingestion & Risk Scoring

Automated pipeline to fetch, process, and score NYC housing data for building and area risk assessment.

- As a platform, I want to ingest HPD violation data on a weekly basis so that building risk scores remain current.
- As a platform, I want to ingest 311 complaint data so that tenant-reported issues are factored into risk assessments.
- As a platform, I want to calculate area-based safety scores that reflect changes over time so that trends in neighborhood safety are visible.
- As a platform, I want to aggregate violation and complaint data at the landlord level so that landlord portfolios provide meaningful risk signals.

### Search & Browse City Heatmap

Interactive map experience allowing users to visually explore NYC housing safety data.

- As a prospective tenant, I want to view an interactive heatmap of NYC color-coded by risk level so that I can quickly identify safer areas to live.
- As a prospective tenant, I want to filter the heatmap by violation type (e.g., lead paint, elevator issues, pest infestations) so that I can focus on risks that matter most to me.
- As a prospective tenant, I want to search for a specific address or neighborhood and see it highlighted on the map so that I can evaluate a location I'm considering.
- As a prospective tenant, I want to zoom into a neighborhood and see building-level risk indicators so that I can compare specific buildings.

### Building Profile & Risk Assessment

Detailed building pages with ML-powered risk scores and historical data.

- As a prospective tenant, I want to view a building's overall risk score so that I can quickly assess its safety.
- As a prospective tenant, I want to see a breakdown of a building's violation history (by type, date, and severity) so that I can understand what issues have occurred.
- As a prospective tenant, I want to see 311 complaints associated with a building so that I know what tenants have reported.
- As a prospective tenant, I want to see how a building's risk score has changed over time so that I can identify improving or worsening trends.

### Neighborhood & Building Discussions

Community forums tied to locations for tenant knowledge sharing.

- As a prospective tenant, I want to read discussion threads about a neighborhood so that I can learn from others' experiences before moving there.
- As a prospective tenant, I want to read discussion threads about a specific building so that I can get firsthand tenant perspectives.
- As a verified tenant, I want to create a new discussion post in my neighborhood's community forum so that I can share my experiences.
- As a verified tenant, I want to reply to existing discussion threads so that I can contribute to ongoing conversations.
- As a verified tenant, I want to report a post or user that violates community guidelines so that the community remains trustworthy.

### Risk-Change Alerts & Subscriptions

Notification system for tracking changes in building and area risk scores.

- As a prospective tenant, I want to subscribe to risk-change alerts for a specific area so that I'm notified when conditions change.
- As a prospective tenant, I want to subscribe to risk-change alerts for a specific building so that I can monitor a building I'm considering.
- As a user, I want to manage my alert subscriptions so that I only receive notifications I care about.
- As a user, I want to receive alerts via email when a subscribed area's risk score changes significantly.

### Landlord Portfolio

Aggregated view of a landlord's properties and their associated risk data.

- As a prospective tenant, I want to view a landlord's full portfolio of properties so that I can assess their track record.
- As a prospective tenant, I want to see aggregated risk scores across a landlord's portfolio so that I can identify patterns of neglect.
- As a prospective tenant, I want to see the total number and types of violations across a landlord's properties so that I can make informed decisions.

### Community Engagement (Verified Tenants)

Features that empower verified tenants to contribute to and curate community content.

- As a verified tenant, I want to upvote helpful posts so that the best information is surfaced to other users.
- As a verified tenant, I want to downvote unhelpful or misleading posts so that low-quality content is deprioritized.
- As a verified tenant, I want to report inappropriate posts so that administrators can take action.
- As a verified tenant, I want to report users who consistently post harmful content so that the community stays safe.

### Account Registration & Verification

User account creation and tenant verification process.

- As a user, I want to create an account with my email and password so that I can access personalized features.
- As a user, I want to log into my account so that I can access my subscriptions and community posts.
- As a user, I want to reset my password via email if I forget it so that I can regain access to my account.
- As a tenant, I want to submit verification documentation so that I can be granted verified tenant status and participate in community discussions.

### Administration & Moderation

Tools for administrators to maintain platform integrity and manage users.

- As an administrator, I want to review flagged posts so that I can remove content that violates community guidelines.
- As an administrator, I want to review flagged users so that I can take action against those who repeatedly violate guidelines.
- As an administrator, I want to manage user roles and permissions so that access levels are properly maintained.
- As an administrator, I want to verify tenant documentation submissions so that only legitimate tenants gain verified status.
- As an administrator, I want to ban or suspend users who repeatedly violate community guidelines so that the platform remains safe and trustworthy.
