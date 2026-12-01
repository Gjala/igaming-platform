# iGaming platform: casino front end, back office and affiliate system

A multi-tenant online casino platform made of three web applications that share one API: the player-facing casino site, a back-office admin panel for operators, and an affiliate portal for partners.

> This repository is a written overview. The source code is private; I'm happy to walk through the architecture and give a live demo on a call.

## The three applications

| Application | Stack | Purpose |
| --- | --- | --- |
| Casino front end | SvelteKit (Svelte 5), TypeScript, Tailwind CSS, Three.js | What players use: lobby, games, bonuses, payments, profile |
| Back office | Angular, TypeScript, NG-ZORRO, ApexCharts | What the operator's staff use: players, payments, risk, bonuses, content |
| Affiliate portal | Angular, TypeScript, Angular Material, ApexCharts | What partners use: campaigns, commission plans, reports, postbacks |

All three talk to a Java (Spring Boot) API over REST, with WebSockets for live updates.

## Casino front end

- **Lobby and search.** Categories, provider filter, recent games and full-text game search.
- **Tournaments.** Live and upcoming tournaments with prize pools, leaderboards and missions.
- **Bonuses.** Deposit-match steps, rakeback, a daily wheel, bonus campaigns the player can opt into, and rollover tracking.
- **Loyalty.** A level-up programme with per-level rakeback and free spins, and a points market where points are redeemed for rewards.
- **Payments.** Fiat and crypto deposits and withdrawals, with a transaction history.
- **Account.** Profile, verification status, password and two-factor settings, self-exclusion, sessions.
- **Refer a friend.** Referral links with commission rates.
- **Multi-tenant and multi-language.** Branding, content and theme come from the tenant configuration. The interface is available in English, German, Spanish, French and Italian.
- **Server-side rendering** for the public pages, with responsive layouts for mobile.

## Back office

The admin panel covers the day-to-day work of running a casino:

- **Players.** Search and filters, a player page with balances, transactions, bets, wagering state, sessions, notes and risk status, plus user groups and tags.
- **Finance.** Transactions, withdrawal requests and batches, payment options.
- **Risk.** Configurable risk rules and a review queue.
- **Games.** Game and provider management, bulk game import, categories, tags, and game ordering per country.
- **Bonuses.** Bonus campaigns with analytics, bonus codes, deposit offers, free-spin campaigns, game weighting for wagering, wheel-spin configuration.
- **Tournaments and loyalty.** Tournaments, tickets, levels and the points market.
- **Content.** Promotions, static pages with a rich-text editor, FAQ and SEO metadata.
- **Platform.** Tenants, regions with a theme editor, operators, roles with granular permissions, and an audit log.

## Affiliate portal

- **Dashboard** with commission, NGR, clicks, registrations and first-time deposits.
- **Campaigns** with tracking links.
- **Commission plans** combining revenue share, deposit share and CPA.
- **Reports** for registrations, activity, media and sub-affiliates.
- **Payments** history.
- **Postbacks** for registration and first-time-deposit events, with URL parameters.

## Back end (Java, Spring Boot)

On the API I designed and built these systems:

- **Multi-tenancy.** One deployment serves several brands, each with its own configuration, content and theme.
- **Risk scoring.** Configurable rules score a player when an event matches their conditions; high scores land in a review queue for staff.
- **Tournaments.** Prize pools, wager-based scoring and leaderboards.
- **Points market.** Players earn points and redeem them for rewards, with stock limits and a purchase history.
- **Bonus campaigns.** Campaigns players opt into, with wagering requirements and rollover tracking.

## How it was built

I designed and built the three front-end applications end to end, and the back-end systems listed above.
