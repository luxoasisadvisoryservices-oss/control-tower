# LOHH Landlord Pipeline Spec

Created: 2026-12-14
Business: Lux Oasis Holiday Homes
Status: proposal for review, not live
Audience: every agent that reads Control Tower (Codex, Hermes, Claude and others)

This spec tells agents how landlord acquisition for revenue-share units works, what they may do on their own, and what always waits for Damiano. Commercial terms, names, contacts and money figures are kept out of this file on purpose, because this repository is public. They live in the private LOHH landlord playbook.

## 1. Goal

Sign revenue-share units, not activity. Targets:

- 3 signed units by 2027-02-28.
- 10 signed units by 2027-06-30.
- Each signed unit live and bookable within 21 days of signing.

## 2. Single source of truth

| What | Where | Who writes it |
| --- | --- | --- |
| Lead records and stages | Landlord Desk (private app) | Damiano, or an agent on his instruction |
| Offer, scripts, objections, targets | Private LOHH landlord playbook | Damiano; agents propose edits |
| Proposal decks and estimates | LOHH proposal engine (private) | Agents draft, Damiano approves |
| Pipeline rules for agents | This file | Changed only by a reviewed pull request |
| Portfolio status shown on the dashboard | `assets/data.js` | Reviewed pull request |

If two sources disagree, Landlord Desk wins for a lead's stage and the private playbook wins for terms. Agents report the conflict instead of choosing.

## 3. Pipeline stages

Use the Landlord Desk stage names exactly:

1. `new` - lead captured, nothing sent yet
2. `contacted` - first message sent by Damiano
3. `responded` - owner or agent replied
4. `info_received` - unit details received
5. `review_in_progress` - suitability and licensing checks running
6. `review_sent` - estimate or deck sent
7. `call_booked` - walk-through call booked
8. `proposal_sent` - final proposal with terms sent
9. `negotiation` - terms being agreed
10. `won` - agreement signed, onboarding starts
11. `lost`, `unresponsive`, `not_suitable` - closed, with a one-line reason

Rules:

- At most 2 follow-ups per lead. After that the lead moves to `unresponsive`.
- A lead moves to `not_suitable` as soon as the unit fails the licensing or suitability checks. Agents say so plainly; they do not soften a long-term verdict into an STR pitch.

## 4. Weekly operating targets

| Measure | Weekly target |
| --- | --- |
| New conversations started | 30 (about 10 agents, 15 LinkedIn, 5 referrals or inbound) |
| Qualification calls booked | 6 |
| Estimates or decks sent | 3 |
| Leads in negotiation | 1 to 2 |
| Signed units | 1 every 2 to 3 weeks |

The conversion rates behind these targets are assumptions. After four weeks of data, agents should recalculate them from Landlord Desk and propose new targets.

## 5. Qualification checks (before any proposal)

An agent may run these on its own:

1. The area allows holiday homes under DET rules, and the purchase agreement does not ban short-term letting.
2. The unit is not a hotel apartment.
3. A developer NOC is needed or not.
4. The owner suitability checklist (private) passes.
5. The proposal engine verdict: STR win, STR loss or borderline.

DET fees, the permit-fee waiver and Tourism Dirham rates change. Agents must check DET's current rules on the day before quoting any of them.

## 6. What agents may do without asking

- Research a building, area or market and record findings on the lead.
- Run the qualification checks above.
- Draft estimates, decks, messages and follow-ups for Damiano to review.
- Prepare the weekly contact list and the weekly numbers.
- Flag stalled leads: no movement in 7 days at `review_sent` or later.

## 7. What always waits for Damiano

- Sending any message to an owner, agent or supplier.
- Any WhatsApp message to someone who has not opted in. Cold WhatsApp is never allowed (PDPL and Meta rules).
- Quoting or changing fees, splits, referral payments or terms.
- Any spend, including ads.
- Signing, publishing, or adding names, contacts or money figures to this public repository.

## 8. Onboarding checklist for a `won` unit

1. Agreement signed and owner documents collected.
2. DET Property Management Letter signed; unit permit applied for.
3. Insurance in place and approved smart lock fitted.
4. For switchers: notice served to the previous manager, forward bookings mapped, old listing closed.
5. Furnishing and guest kit in place.
6. Photos and listing copy done.
7. Listing live in Hostaway and connected to the booking channels.
8. Pricing set in PriceLabs from the proposal figures.
9. Owner added to the monthly statement run, with a 30-day check-in booked.

## 9. Proposed Control Tower module (not built)

A "Landlord pipeline" panel on the LOHH project card that shows counts only:

- leads by stage (no names)
- this week's conversations against the target of 30
- signed units against the 3 and 10 goals
- stalled leads count

Counts would be copied into `assets/data.js` by a reviewed pull request, the same way other portfolio data is updated. No lead-level data is published. Building this panel waits for Damiano's go-ahead and for four weeks of real pipeline numbers.

## 10. Open decisions (owner: Damiano)

- Confirm the triggers for each fee tier.
- Choose one agent referral scheme.
- Approve the owner suitability checklist.
- Approve or reject the click-to-WhatsApp ad test.
