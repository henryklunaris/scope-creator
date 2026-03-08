# [Your Company Name]

## Speed-to-Lead AI Agent (Outbound)

Use case: Outbound voice AI agent for real estate lead qualification with CRM integration (Keap), call routing, and SMS follow-up.

---

## Timeline

### Rollout Plan

- **Week 1:** Analyse all the scripts and conversational flows + create foundation to build on + onboarding + connection to Keap and other platforms.
- **Week 2:** Create conversational flows via expert prompt engineering, this helps with making the AI agent sound natural and follow the scripts and edge cases, testing included.
- **Week 3:** Interconnect everything so that it works seamlessly with the current tech stack and is notified of results via Keap.
- **Week 3+:** 5 leads per day initially. Controlled test to refine the AI script and validate call quality. Then 10 to 25 leads per day. Expanded testing with script refinements.

The AI script is never perfect on day one. Starting small lets us iterate without risking high-value leads.

## What We Need to Start

| Item | Details | Status |
|---|---|---|
| SDR / Closer Scripts | Current scripts used for initial contact and qualification. | Received |
| Call Recordings | Examples of successful SDR and closer calls, if available. | Pending |
| Keap API Access | API credentials or admin access for integration and field mapping. | Pending |
| Keap Field Mapping | Which fields hold lead source, SDR notes, property details, motivation. | Pending |
| RingCentral Access | Access or contact person for phone system setup and number config. | Pending |
| Lead Definitions | Definitions of hot vs. warm leads and routing rules. | To Discuss |

## Assumptions

- We assume the landing page form goes directly into Keap. If it uses a different path (e.g., Google Form), we can adjust.
- X team continues handling follow-ups during the MVP phase. The AI does not replace them until Phase 2.
- SMS campaigns as a lead source are not included in the MVP. To be scoped separately once we understand the system.
- The AI agent operates during U.S. business hours (Eastern Time) unless otherwise specified.
- Script refinements during testing are included (up to 3 revision cycles).
- The client will designate a point of contact for questions and approvals during the build.
- Ongoing running monthly costs for voice AI, telephony, and automation hosting are the client's responsibility after deployment. These will be outlined separately. For reference, the running costs are around $120-200 USD per ~1200 calls.

## Investment

### Phase 1: MVP (Speed-to-Lead AI Agent)

| Deliverable | Price (USD) |
|---|---|
| Keap integration (API setup, trigger configuration, field mapping) | $500 |
| n8n automation workflows (lead intake, call trigger, SMS, data sync) | $40 |
| AI voice agent build + prompt engineering (outbound caller with qualification script) | $1,300 |
| Inbound AI agent (callback handling on the same number) | $450 |
| SMS automation (missed call follow-up) | $500 |
| Phone number provisioning and configuration | $350 |
| Controlled rollout support (5 leads/day, script refinement, up to 3 revision cycles) | $300 |
| **Phase 1 Total** | **$3,850 USD** |

### Phase 2: Full System (Scoped After MVP)

Phase 2 builds on the validated MVP to create a complete, hands-off lead handling system. The exact scope and pricing will be confirmed after Phase 1 is live and we have real data on call patterns, lead behavior, and any adjustments needed.

Planned Phase 2 deliverables:

- **Warm transfers to closers.** Live handoff via RingCentral when a closer is available during the AI call.
- **Appointment booking for multiple closers.** Cal.com setup synced to each closer's Google Calendar, allowing the AI to book directly into available slots.
- **Full Keap automation.** All follow-up sequences, status updates, and lead routing handled automatically through Keap, eliminating the need for X outbound team and the manual Google Sheets tracking.
- **Further Refinement.** There will most likely be changes to implement from Phase 1 that will fall out of the scope of the initial build so we're keeping the below an estimate.

**Phase 2 Estimated Range:** ~$9,000 USD

Note: Phase 2 pricing is an estimate and will be finalized based on the specific requirements that emerge from the MVP. We want to get Phase 1 right first, learn from real calls, and then scope Phase 2 with full clarity on what the system needs.

## Next Steps

1. Alignment call to confirm scope and clarify open questions.
2. Data handoff: CRM access, call recordings, and RingCentral contact.
3. Kickoff: development begins on integration, agent build, and system setup.
4. Controlled launch: 5 leads/day with daily call quality reviews.
5. Full rollout once quality benchmarks are met.
