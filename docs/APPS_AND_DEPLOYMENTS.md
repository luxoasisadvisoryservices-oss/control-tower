# Apps and where they are deployed

Shared reference for Damiano and every agent (Codex, Hermes, Claude). Read this before working on an app or its deployment.

- Checked: 14 Dec 2026, from the GitHub repos in `luxoasisadvisoryservices-oss` and the Lux's Lovable workspace.
- "Live" means the address loaded on 14 Dec 2026. It says nothing about features, payments or data.
- Sign-in apps are listed without their address on purpose, because this repo is public. Ask Damiano for them.
- No credentials, client data or unpublished preview links belong in this file.
- The same list is in `docs/apps.json` for tools that read JSON.

## Live public sites and apps

| App | What it is | Repo | Hosted on | Live address | Status |
|---|---|---|---|---|---|
| Nest Match | B2B property marketplace for owners, operators, agents and service providers, Dubai first | `nest-match-52f06687` (Lovable syncs to it) | Lovable, published, custom domain | https://nest-match.com | Live |
| Oasis Revenue Lab website | Revenue management for short-term rentals | `oasis-revenue-lab` | Static site, host not stated in repo | https://www.oasisrevenuelab.com | Live |
| Oasis Guest Lab website (formerly Conviva) | AI guest communication on WhatsApp | `conviva-live` | Static site, host not stated in repo | https://oasisguestlab.ai | Live |
| Lux Oasis Advisory & Services website | Group site and directory of the businesses | `lux-oasis-advisory-website` | Vercel | https://luxoasisadvisory.com | Live |
| Lux Oasis Holiday Homes website | Holiday homes for guests and management for owners | `lohh-website` | Cloudflare Workers (`wrangler.jsonc`, Python build) | https://luxoasisholidayhomes.com | Live |
| Lux Oasis Interiors & Renovation website | Renovation project management for investors and STR owners | `lux-oasis-renovation` | Static site, host not stated in repo | https://luxoasisrenovations.com | Live |
| Lux Oasis Entertainment website | Stage operations, crew and venue openings | `lux-oasis-entertainment` | Vercel | https://lux-oasis-entertainment.vercel.app | Live on Vercel; https://luxoasisentertainment.com did not answer on 14 Dec 2026 |
| Control Tower | This portfolio dashboard (static snapshot) | `control-tower` | Vercel | https://control-tower-lovat.vercel.app | Live |

## Live, sign-in only (address kept out of this public repo)

| App | What it is | Repo | Hosted on | Status |
|---|---|---|---|---|
| ORL platform | Client dashboard, API and Telegram bots for Oasis Revenue Lab | `orl` | Own server behind Caddy (`deploy/`), on an oasisrevenuelab.com subdomain | Live, sign-in page loads |
| Landlord Desk | LOHH owner outreach: contacts, leads, WhatsApp conversations | `lohh-owner-outreach` | Vercel, Turso database | Live, sign-in page loads |

## Not deployed or not found live

| App | What it is | Repo or place | Status |
|---|---|---|---|
| TripMyRide | Sports travel trip builder, Cloudflare Worker setup | `tripmyride` | No public address found; README says no custom domain is set up yet |
| ORL Mobile Preview | Phone preview of the ORL dashboard with sample figures | Lovable only | Not published |
| Lux Oasis AI OS | Internal agent and workflow tooling | `lux-oasis-ai-os` | Not deployed (README) |
| Oasis agents | Earlier ORL revenue agent code | `Oasis-agents` | Superseded by `orl`; not a separate site |
| Conviva unit onboarding page | Single page form from April 2026 | `conviva-onboarding` | Host not found |
| SIMPLE ORL preview | One-commit copy of the ORL website | `SIMPLE-oasis-revenue-lab_21-PREVIEW` | Not deployed as its own site |
| Nest-Match (old repo) | Empty | `Nest-Match` | Unused; the live code is in `nest-match-52f06687` |

## Keeping this current

Update this file and `docs/apps.json` together whenever an app gets a new address, host or status, and change the "Checked" date.
