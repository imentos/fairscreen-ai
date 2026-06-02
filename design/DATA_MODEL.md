# FairScreen AI Data Model

## Entities

### User

Represents the landlord or property manager.

Fields:
- id
- name
- email
- created_at

### Property

Represents a rental unit or listing.

Fields:
- id
- user_id
- name
- address
- monthly_rent
- availability_date
- created_at

### ScreeningCriteria

Represents the landlord's criteria for one property.

Fields:
- id
- property_id
- min_income_ratio
- min_credit_score
- pets_allowed
- max_occupants
- required_documents
- criteria_version
- created_at

### Applicant

Represents a rental applicant.

Fields:
- id
- property_id
- name
- email
- phone
- desired_move_in_date
- status
- created_at

### Document

Represents an uploaded applicant document.

Fields:
- id
- applicant_id
- type
- file_url
- original_filename
- parsed_status
- created_at

### ScreeningReport

Represents the generated screening packet.

Fields:
- id
- applicant_id
- criteria_id
- completeness_score
- summary
- criteria_matches
- missing_items
- needs_review_items
- decision_notes
- generated_at

## Status Values

Applicant status:
- draft
- documents_uploaded
- needs_review
- reviewed
- archived

Document parsed status:
- pending
- parsed
- failed

Criteria match status:
- pass
- review
- missing
- not_applicable

## First Database Recommendation

Use Supabase for the MVP:
- Auth
- Postgres
- Storage for uploaded files
- Row-level security
- Simple dashboard hosting compatibility

Keep AI extraction in a server endpoint so sensitive file handling does not happen in the browser.
