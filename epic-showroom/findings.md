# Epic Showroom Integration — Research Findings

> Generated: 2026-07-21
> Source: Web research synthesis

---

## 1. What Is Epic Showroom

Epic Showroom is Epic's vendor/partner marketplace, launched January 2024 as the successor to App Orchard. It is the primary discovery surface where Epic customer organizations (health systems, hospitals, clinics) find, evaluate, and activate third-party applications that integrate with Epic EHR.

**Scale:** 1,000+ apps listed as of April 2026, 200+ added since September 2025. Toolbox-designated apps grew ~20% in that period.

**What it does for vendors:** Discoverable, vetted presence in Epic's ecosystem. Health systems can filter by integration type (FHIR, HL7, CDS Hooks), use-case category, and tier. A Showroom listing is NOT an Epic endorsement — it is a catalog entry indicating an established integration pattern.

---

## 2. Showroom Tier Structure

| Tier | Description | Cost | Requirements |
|---|---|---|---|
| **Connection Hub** | Basic self-attested listing | ~$500/yr | At least 1 live Epic customer connection |
| **Toolbox** | Curated, Epic-recommended Blueprints | ~$1,700–1,900/yr (Vendor Services) | Must follow Epic's prescribed Blueprint for category; not self-selected |
| **Workshop** | Deep co-development with Epic engineering | Invite-only | Relationship-driven; not a published application process |

New Toolbox categories added 2025–2026: Collaborative Care Plans, ECG Management, Nursing Quality Metrics.

**Brook target:** Connection Hub (near-term) → Toolbox via Collaborative Care Plans Blueprint.

---

## 3. Integration Methods

### 3a. FHIR R4 REST APIs (Primary Path)

Main modern integration surface. Endpoint: `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/`

Epic publishes 750+ no-cost APIs conforming to US Core Implementation Guide (USCDI v3). Required for ONC 21st Century Cures Act compliance.

**Key FHIR resources for chronic care:**

| Resource | Use Case | Read/Write |
|---|---|---|
| Patient | Identity, demographics | Read |
| Condition | Problem list (DM, HTN, COPD, CHF) | Read |
| Observation | Vitals, labs (HbA1c, BP, eGFR), device readings | Read + Write |
| MedicationRequest | Prescribed medications, dosing | Read |
| MedicationStatement | Patient-reported medication use | Read |
| AllergyIntolerance | Drug allergy safety context | Read |
| DiagnosticReport | Lab panels, structured results | Read |
| CarePlan | Existing care plans; write-back goals | Read + Write |
| Goal | Clinical targets (target HbA1c, weight, BP) | Read + Write |
| Appointment | Visit history, care gap identification | Read |
| DocumentReference | Clinical notes, CCDs, care summaries | Write |
| Questionnaire / QuestionnaireResponse | PHQ-9, GAD-7, SDOH screeners | Read |
| Communication | Patient messaging context | Read |

Epic adds proprietary extensions prefixed `http://open.epic.com/FHIR/StructureDefinition/...`, documented per-resource at fhir.epic.com.

**International Patient Summary (IPS):** Available from May 2025 Epic release as a FHIR Bundle — relevant for comprehensive patient context on enrollment.

### 3b. SMART on FHIR (App Launch Framework)

OAuth 2.0 + OpenID Connect framework for how apps launch and scope data access. Two launch patterns:

- **EHR Launch:** Clinician clicks button in Epic Hyperspace → Epic passes `launch` context (patient ID, encounter) → app launches in iframe with patient context pre-loaded. Critical for surfacing Brook insights in clinical workflow.
- **Standalone / Patient Launch (MyChart):** Patient-facing app launches independently; user authenticates via MyChart credentials. Relevant for Brook+.

### 3c. CDS Hooks

HL7 standard for real-time, event-driven clinical decision support embedded in clinician workflow. When a clinician performs a defined action, Epic POSTs a JSON hook request to Brook's external service; Brook returns "cards" rendered natively in Epic's UI.

**Epic-supported hook types:**
- `patient-view` — fires when clinician opens patient chart
- `order-select` — fires when clinician selects an order
- `order-sign` — fires when clinician signs an order

All three are directly relevant to chronic care workflows.

**Example card response:**
```json
{
  "cards": [{
    "summary": "HbA1c 9.2% — consider care intensification",
    "indicator": "warning",
    "detail": "Last HbA1c (2026-07-01): 9.2%. Brook care plan goal: <7.5%.",
    "suggestions": [{"label": "Open Brook Care Dashboard"}],
    "links": [{"label": "Brook Dashboard", "url": "https://...", "type": "smart"}]
  }]
}
```

Response must arrive within ~5 seconds or Epic suppresses the card.

### 3d. HL7 v2 Bridges (Legacy / Event Streaming)

Epic's integration engine for HL7 v2 messages (ADT admissions/discharge, ORM orders, ORU results). Mature event streaming path. Not self-service — requires configuration by health system IT at each site. Brook's current UMMH integration uses this path via Redox.

### 3e. FHIR Subscriptions (R4)

Epic has implemented FHIR Subscription API for events like admissions, discharges, lab results with webhook delivery. Support is instance-specific — not all Epic deployments have this enabled. Requires health system IT configuration. Design architecture to work without relying on it.

---

## 4. Authentication

### Backend Services (System-to-System)

For Brook's server-side data pipeline with no human user:

1. Generate RSA public/private key pair
2. Register public key with each Epic health system
3. At runtime: sign a one-time-use JWT (RS256/RS384)
4. POST JWT to Epic's token endpoint → receive short-lived access token
5. Use access token (bearer) for FHIR API calls

**JWT client assertion required fields:**
- `iss` / `sub`: Brook's Client ID
- `aud`: Epic's token endpoint URL (per health system)
- `exp`: max 5 minutes
- `jti`: unique identifier (prevents replay)

**Per-site requirement:** Each health system must register Brook's public key in their Epic environment independently.

### Authorization Code / SMART on FHIR (User-Facing)

For EHR-launched SMART app and patient-facing flows:

1. App redirects to Epic's authorization server with `launch` parameter (EHR Launch) or PKCE standalone flow
2. User authenticates via Epic credentials (clinician) or MyChart (patient)
3. Epic returns auth code → app exchanges for access token + refresh token
4. Token scoped to authenticated user's accessible data

---

## 5. Vendor Onboarding Process

**Step 1 — Developer Account (Free)**
Register at open.epic.com. Grants sandbox access, FHIR API explorer, app registration.

**Step 2 — App Registration**
Register at fhir.epic.com. Specify: required FHIR resources + scopes, launch type, redirect URIs or public key. Epic assigns Client IDs.

**Step 3 — Build + Test in Public Sandbox**
Endpoint: `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/`
Free, synthetic data. Note: sandbox does NOT enforce production rate limits.

**Step 4 — Enroll in Vendor Services (~$1,700–1,900/yr)**
Required for Showroom listing eligibility. Provides: richer sandbox, proprietary API access, Epic support channel.

**Step 5 — Epic Security Review**
Application questionnaire + threat model + data flow diagrams + HIPAA/SOC 2 attestation.

**Step 6 — Secure Sponsor Health System**
UMMH (existing Epic shop + Brook customer) is the natural candidate. One live production deployment is required for Connection Hub listing.

**Step 7 — Per-Site Production Activation**
Every health system activates independently — IT configuration, potentially a separate security review, data governance approval. 4–8 weeks per site. Most underestimated friction point.

**Timeline:** 3–6 months from Vendor Services enrollment to first Showroom listing.

---

## 6. Epic's AI and LLM Landscape

**Epic's internal AI strategy:**
- **Cosmos AI / Comet:** Epic's foundational LLM trained on de-identified data from 290M+ patients
- **Agent Factory (HIMSS 2026):** No-code platform for Epic health system *customers* to build and deploy AI agents within Epic. First-party agents: Art (documentation), Penny (prior auth), Emmie (patient engagement)
- **Partnerships:** Microsoft Azure OpenAI (Nuance DAX), Abridge (AI scribe) via Workshop co-development

**Critical nuance:** Agent Factory is for Epic's customers (health systems) to build agents — NOT for external vendors to plug AI into Epic. There is no dedicated "AI vendor track" in Showroom.

**What this means for Brook:**
- Enter through standard FHIR/SMART/CDS Hooks path
- CDS Hooks is the correct and available mechanism for AI card delivery in Epic
- SMART EHR Launch is the path for Brook's care management dashboard within Hyperspace
- Monitor Workshop program for potential future co-development opportunity (invite-only)

---

## 7. Key Gotchas

1. **Per-site activation is the biggest hidden cost.** Showroom listing ≠ production access anywhere. 4–8 weeks per site.

2. **Security reviews stack.** Epic's review + each health system's independent review. Budget months.

3. **Rate limits not published.** Not publicly documented; vary by endpoint and scope. Design for exponential backoff + caching.

4. **FHIR write access is tightly controlled.** Requires explicit write scopes + health system Epic admin configuration (flowsheet row mappings, care plan templates).

5. **Narrow your scope requests.** Requesting too many scopes — especially bulk/population-level `$export` — raises flags and lengthens review.

6. **Epic version variance.** Health systems upgrade on their own schedule. FHIR behavior may differ across Epic release versions.

7. **Bulk data requires separate approval.** FHIR `$export` for population-level queries is not default; requires explicit health system approval per site.

8. **BAA with each health system.** Not with Epic. Budget legal time per deployment.

9. **Agent Factory is not for external vendors.** Do not plan around it for Brook's AI delivery.

---

## 8. Recommended Path for Brook

Given chronic care AI focus and UMMH as natural sponsor:

1. **Immediate (0–2 weeks):** Register at open.epic.com + fhir.epic.com. Explore public sandbox. Map required FHIR scopes for chronic care read use case.

2. **Near-term (1–2 months):** Enroll in Vendor Services. Prerequisite for everything downstream.

3. **Build in parallel:**
   - Backend Services auth flow (JWT client assertion)
   - FHIR read: Condition, Observation, MedicationRequest for a synthetic patient
   - CDS Hooks `patient-view` service returning a Brook care insight card
   - SMART EHR Launch stub for Brook's care management UI

4. **Sponsor health system:** Engage UMMH about a direct Epic FHIR pilot alongside (not replacing) the existing Redox connection.

5. **Connection Hub listing** after UMMH goes live in production.

6. **Toolbox via Collaborative Care Plans Blueprint** — research blueprint requirements once live.

---

## 9. Key URLs

- https://open.epic.com — Developer portal (free, start here)
- https://fhir.epic.com — FHIR API docs + sandbox
- https://fhir.epic.com/Documentation — Full FHIR API documentation
- https://vendorservices.epic.com — Vendor Services enrollment
- https://cds-hooks.org — CDS Hooks specification
- Sandbox FHIR endpoint: `https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4/`

---

## 10. Sources

- Epic Showroom launch (Jan 2024): fiercehealthcare.com
- Epic Showroom step-by-step guide: mindbowser.com/guide-to-epic-showroom/
- Showroom publishing guide (formerly App Orchard): saga-it.com/blog/epic-showroom-app-orchard-publishing
- Epic FHIR API docs: fhir.epic.com/Documentation
- SMART Backend Services auth: docs.intraconnects.com/docs/ehr-basics/epic/Auth/Backend/
- CDS Hooks practical guide: medblocks.com/blog/hl7-cds-hooks-a-practical-guide
- Agent Factory / HIMSS26: fiercehealthcare.com/ai-and-machine-learning/himss26-epic-expands-ai-roadmap
- "Epic's New AI Agents Are Real. The Platform Story Is Not.": rewskidotcom.substack.com
- Open@Epic 2026 return: epic.com/epic/post/openepic-to-return-in-2026
- CareSimple Toolbox designation (RPM precedent): caresimple.com/caresimple-epic-toolbox-designation-2025/
- Epic integration timeline: digitalhealth.folio3.com/blog/how-long-does-epic-integration-take/
- Epic EHR integration guide 2026: arkenea.com/blog/integrating-healthcare-app-with-epic-ehr/
