# Data Framework
## A minimum, privacy-conscious structure for the pilot

### 1. Design rule

Collect only the information needed to answer a defined research question.

**Do not upload real project data, personal data, client information, addresses, drawings, BIM models, contracts or commercially confidential material to this public repository.**

### 2. Candidate data categories

| Category | Possible fields | Initial treatment |
|---|---|---|
| Project timing | building type, planned duration band, actual duration band | Use ranges |
| Cost variation | variation band, broad cause category | Avoid exact budgets |
| Procurement | material category, lead-time band, delay category | Avoid supplier-sensitive terms |
| Project context | broad building type and scale | Avoid addresses and unique descriptions |

These are candidate fields only. The pilot group must approve the final schema before collecting real information.

### 3. Synthetic example

The following record is fictional and illustrative:

```json
{
  "record_id": "example-001",
  "building_type": "residential",
  "project_scale": "small",
  "planned_duration_band": "6-12 months",
  "actual_duration_band": "12-18 months",
  "variation_cause": "scope_change",
  "procurement_category": "building_services",
  "lead_time_band": "3-6 months",
  "data_status": "synthetic_example"
}
```

### 4. Anonymisation is not a checkbox

Removing names does not necessarily make information anonymous. Combinations of project type, location, unusual costs, dates or other details may identify a project or organisation.

The pilot needs a documented screening process covering aggregation thresholds, rare categories, small sample sizes and linkage with external information. If risk cannot be adequately controlled, the information must not be included.

### 5. Proposed workflow

1. Define the research question and fields.
2. Explain intended use to contributors.
3. Confirm contributors are authorised to share the information.
4. Receive contributions through a controlled channel separate from GitHub.
5. Screen and minimise information before analysis.
6. Restrict access to authorised people.
7. Review aggregated outputs for disclosure risks before publication.
8. Apply an agreed retention and deletion schedule.

### 6. Legal and technical boundary

Before real data is collected, establish applicable legal bases, responsibilities, contributor information, security measures and rights procedures. Specialist advice is required where personal data, trade secrets, contractual restrictions or competition-sensitive information may be involved.

GitHub can host public documentation, schemas and synthetic examples. It is not the secure data repository for this project.
