# Epic Showroom Integration

> Workstream: Direct Epic FHIR integration + Epic Showroom vendor listing
> Status: POC / Research
> Created: 2026-07-21
> Linear: https://linear.app/brook-health/project/programs-and-integrations-epic-showroom-integration-05603cdffa4f
> Notion: https://app.notion.com/p/3a5df47a35be8169bc1bdc059a6efc16

## Context

Brook's current Epic integration (UMMH / UMass Memorial Health) runs through **Redox** as an HL7 intermediary. This workstream establishes a **direct FHIR R4 integration** with Epic — required for an Epic Showroom listing and for delivering AI-driven insights at the point of care via CDS Hooks and SMART on FHIR.

Epic Showroom (launched Jan 2024, successor to App Orchard) is the primary marketplace where Epic health systems discover and activate third-party apps. 1,000+ apps listed as of April 2026.

## Integration Stack

| Layer | Approach |
|---|---|
| Auth (backend pipeline) | Backend Services — JWT client assertion (RS256), no user in the loop |
| Auth (user-facing) | SMART on FHIR — Authorization Code with EHR Launch context |
| Data read | FHIR R4: Condition, Observation, MedicationRequest, AllergyIntolerance, etc. |
| AI delivery | CDS Hooks `patient-view` — Brook AI care insight cards rendered natively in Epic |
| UI embedding | SMART EHR Launch — Brook care management dashboard embedded in Epic Hyperspace |
| Data write | FHIR write (Observation, CarePlan, DocumentReference) — explicit scope approval per health system |

## Showroom Tier Path

| Tier | Cost | Requirement |
|---|---|---|
| Connection Hub | ~$500/yr | 1 live Epic customer connection |
| Toolbox | ~$1,700–1,900/yr (Vendor Services) | Blueprint compliance (Collaborative Care Plans) |
| Workshop | Invite-only | Strategic co-development relationship |

**Sequencing:** Vendor Services enrollment → sandbox POC → UMMH live pilot → Connection Hub → Toolbox

## Key Links

- [open.epic.com](https://open.epic.com) — Epic developer portal (free)
- [fhir.epic.com](https://fhir.epic.com) — FHIR API docs + sandbox
- [vendorservices.epic.com](https://vendorservices.epic.com) — Showroom enrollment (~$1,700–1,900/yr)
- [cds-hooks.org](https://cds-hooks.org) — CDS Hooks spec

## Directory Structure

```
epic-showroom/
├── README.md          # This file — overview and orientation
├── findings.md        # Full research synthesis (Epic Showroom, FHIR, CDS Hooks, auth)
├── spec/              # Integration spec documents (TBD)
├── wire-pocs/         # Code POCs — auth, FHIR queries, CDS Hooks service
└── reference/         # Epic API reference notes, scope lists, resource mappings
```

## Critical Constraints

- **Per-site activation:** Every health system activates independently (4–8 weeks/site). Showroom listing ≠ production access anywhere.
- **3–6 months** from Vendor Services enrollment to first Showroom listing.
- **Stacked security reviews:** Epic review + separate health system review per site.
- **FHIR write access** requires explicit scope approval + Epic admin configuration at each health system.
- **Agent Factory is closed** to external vendors — CDS Hooks is the correct AI delivery path.
- **BAAs** are with each health system individually, not with Epic.
