# FairScreen AI MVP PRD

## Product Positioning

FairScreen AI helps small landlords turn tenant application documents into clear, consistent screening notes. The product does not automatically approve or deny applicants. It organizes information, checks landlord-defined criteria, identifies missing items, and creates a review packet for a human decision.

## Target User

Primary user: small landlords and small property managers managing 1-20 rental units.

Early buyer profile:
- Reviews rental applications manually.
- Receives PDF applications, pay stubs, references, and screening reports by email.
- Wants a more consistent process without adopting a full property management platform.
- Is sensitive to compliance risk and documentation quality.

## MVP Goal

Validate whether landlords will pay for an AI-generated screening summary based on applicant documents they already collect.

Success criteria:
- 5-10 landlords review the workflow and understand the value within 60 seconds.
- At least 3 landlords submit a beta request or agree to test with a sample applicant packet.
- At least 1 landlord says they would pay $9-$19 per report or $49-$99 per month.

## Core Workflow

1. Landlord creates a property profile.
2. Landlord defines screening criteria.
3. Landlord uploads existing applicant documents.
4. System extracts relevant fields.
5. System generates a screening packet:
   - applicant summary
   - criteria matches
   - missing information
   - needs-review flags
   - decision notes template
6. Landlord reviews and saves the packet.

## MVP Features

Must have:
- Property criteria setup
- Applicant packet upload UI
- Document checklist
- AI-style screening summary
- Criteria match status
- Missing information section
- Decision notes section
- Export-ready report layout

Can be manual or mocked initially:
- File parsing
- AI extraction
- PDF generation
- Authentication
- Payment

Not in MVP:
- Automatic tenant approval or rejection
- Tenant-facing portal
- Credit/background check API integration
- Application fee collection
- Team permissions
- Legal advice or final adverse-action automation

## Compliance Guardrails

The product should consistently communicate:
- FairScreen AI does not make final rental decisions.
- Landlords must review all outputs.
- Screening criteria should be defined before reviewing applicants.
- The same criteria should be applied consistently to all applicants for the same property.
- The product should avoid protected-class analysis or suggestions.

## Pricing Hypothesis

Initial pricing to test:
- $9-$19 per screening packet
- or $49-$99 per month for a small landlord plan

The first paid version can offer manual-assisted reports before full automation.
