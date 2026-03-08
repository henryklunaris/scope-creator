# Pricing Reference

This file contains standard pricing patterns extracted from past client scopes. Use these as defaults when generating scopes. Adjust based on project complexity.

## Standard Line-Item Pricing

| Deliverable | Price Range (USD) | Notes |
|---|---|---|
| Initial assistant setup / foundation build | $1,300 - $4,500 | Includes account creation, permissions, core config |
| CRM integration (Keap, ZOHO, GHL, etc.) | $500 - $3,000 | Known CRMs (Keap, ZOHO, GHL) at lower end. New/unfamiliar CRMs: ~$3,000 / 10 days. Factor in client coordination time for access. |
| Outbound AI voice agent + prompt engineering | $1,300 | Qualification scripts, call handling |
| Inbound AI agent (callback handling) | $450 | Same number as outbound |
| SMS automation (missed call follow-up) | $500 | |
| Phone number provisioning and configuration | $350 | Twilio, RingCentral, etc. |
| n8n automation workflows | $40 - $500 | Lead intake, call trigger, data sync |
| Call analytics and KPI tracking | $2,000 | Duration, sentiment, outcomes, summaries |
| Call transcription and storage | $3,000 | Includes vector storage (Pinecone), email updates |
| Showroom/location lookup integrations | $5,000 | Postcode-based, hours management |
| Australian accent and timezone config | $1,200 | Voice selection, timezone-aware interactions |
| Automated email notifications | $1,500 | Summaries to customer care |
| Booking integrations (external platforms) | $3,500 - $4,000 | 14 days. Anything booking-related should be ~$4K. New platforms take longer. |
| Rollout support (controlled testing, refinement) | $300 | Includes up to 2 revision cycles (3 days each) |

## Phase Structure

Projects are typically split into phases:

- **Phase 1 (MVP):** Core build with line-item pricing and a clear total. Keeps risk low and builds trust.
- **Phase 2 (Full System):** Scoped after Phase 1 is live. Always presented as an estimated range, not a fixed quote. Finalized based on real data from Phase 1.

## Revision Policy

- 2 revision cycles included (3 days each)
- After revisions: $150/hr
- Each revision period = client does as many test calls as they want, then we update

## Running Costs (Client Responsibility)

- Voice AI + telephony + automation hosting: ~$120 - $200 USD/month per ~1,200 calls
- These are outlined separately and are the client's responsibility after deployment

## Consultation/Retainer Pricing

- Weekly 1-hour consultation call: 4 calls/month
- Dedicated Slack channel with 24h SLA
- Optional hands-on support at $150/hr (pre-approved before billing)

## Payment Structure

- 100% upfront per phase
- Payment via Stripe or Wise
