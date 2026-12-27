# ARIXEN GAME CENTER — Universal Card Ecosystem, Global Arena & Daily Prize Campaign
**Decision and product requirements record — 2026-12-28**

> Status: product requirements and architecture decisions. This document does not claim that any UI, database, API, game, scheduler, notification, advertising delivery, prize draw, QR redemption, or payment feature has been implemented or tested.

## 1. Purpose and scope

This document records the complete direction discussed for the universal collectible-card system, online card games, the two separate card-game experiences, homepage discovery, and the daily merchant-funded prize/advertising campaign. These capabilities belong to **ARIXEN GAME CENTER** and its independent Game Center Panel. They are not part of ARIXEN GENERAL ADMIN.

The shared card/game technology may be reused internally, but user experiences, card eligibility, merchant data, reward ownership, permissions, and redemption rules must remain explicitly separated.

## 2. Universal collectible-card system

### 2.1 Reusable frame system

The five existing card frames designed for nail collections are the universal frame family. They are to be reused across industries; do not redesign the five frames as a prerequisite.

Keep frame geometry, decorative structure, hierarchy, and placement consistent. The central artwork changes according to the industry and card subject. Text fields may change to fit the album/card while retaining their structural positions (for example album name, card name, ID, category, and other approved labels).

The five rarity colors are universal and immutable across industries:
- **Common — Silver**
- **Rare — Blue**
- **Epic — Purple**
- **Legendary — Burgundy / Wine**
- **Mythic — Gold**

Never recolor rarity by industry. Mythic remains gold in fashion, food, tattoo, jewelry, beauty, and every other category. Rarity should have a progressive visual treatment from the simplest Common to the most elaborate Mythic while remaining legible and consistent.

### 2.2 Industry and album hierarchy

The content hierarchy is:

**Industry → themed albums → five rarity levels → individual cards.**

The frame system is universal; album themes and card subjects are industry-specific. Do not force every industry to share the same album themes.

Examples of existing nail-themed albums discussed:
- Autumn
- Months of the Year
- Zodiac/month symbols in a galaxy (a separate album)
- Sweetie (ice cream and sweet subjects)
- Horror

These are thematic albums, not rarity levels. Other industries should receive their own suitable albums and subjects. Examples include fashion garments/accessories/looks, fast-food products and ingredients, cafe drinks and desserts, makeup products and looks, tattoo styles, jewelry pieces, perfume, and flowers.

The five current frames already exist; preserve them. The central subject/artwork is what adapts to each industry.

## 3. Card attributes and competitive play

Cards should be functional gameplay assets, not merely decorative collectibles. Each industry may define a suitable stat profile. Example candidate attributes (not yet a final balancing schema):

| Industry | Possible attributes |
|---|---|
| Fashion | Design, coordination, creativity, quality, speed |
| Fast food | Taste, ingredient combination, preparation speed, creativity, popularity |
| Cafe | Aroma, taste, presentation, skill, creativity |
| Makeup | Precision, color blending, technique, creativity, longevity |
| Nail art | Delicacy, design, color combination, technique, speed |
| Tattoo | Detail, line precision, creativity, technique, style |
| Jewelry | Delicacy, design, quality, rarity, artistic value |

Game modes to evaluate:
- **Card Duel:** direct two-player comparison.
- **Strategic Card Battle:** players choose cards and actions over multiple turns.
- **Industry Challenge Duel:** competition within one industry.
- **Card Combo:** combinations and synergies between cards.

Rarity must not automatically determine victory. A Common card must be able to defeat a Mythic card through a favorable matchup, strategy, combo, or player decision. Rarity describes collection status and presentation, not an unconditional power ranking.

For online play, the server is authoritative: it validates player turns, eligible card ownership/use, legal moves, random outcomes where applicable, scores, and final results. Never trust client-only scores or results. Define anti-cheat, disconnect/reconnect, timeout, match history, and dispute/audit behavior before production launch.

## 4. Two separate card-game experiences

The platform must expose two clearly distinct entry points. Do not merge their cards, reward ownership, or redemption rules.

### 4.1 Global Arena — public card games

For players who want to play without entering a particular store:
- The player enters a general public game directly.
- The game uses a public/approved cross-industry card pool.
- The pool may contain cards from multiple industries.
- A merchant's private/store-only cards must never become globally visible automatically.
- A card may enter the public pool only when its owner (merchant) or ARIXEN explicitly authorizes the required public-use scope.
- Global Arena prizes are owned, funded, and administered by ARIXEN (or by an explicitly contracted global sponsor under a clearly defined agreement), not silently treated as a store-specific reward.
- Global Arena rewards use a separate inventory, ledger, eligibility policy, claim flow, and reporting system.

Potential match types include cross-industry matches and industry-specific public matches, subject to the card's approved scope.

### 4.2 Business Mall — individual merchant rooms

For players who choose a particular store:
- Every merchant has a separate storefront/room.
- The store has its own cards, albums, games/challenges, campaigns, and rewards.
- Players who enter that store play using that store's eligible card pool and rules.
- Prizes belong to that merchant and are redeemable only at the configured merchant/branch or explicitly configured group of branches.
- A prize from one store must never be redeemable at another store.
- Merchant-only cards and offers must not leak into Global Arena.

Example: a player enters a burger shop's room and wins a burger or discount from that shop. Another player enters a salon's room and wins a salon service. Each reward remains scoped to its issuing merchant and configured branch.

### 4.3 Shared engine, separated experience

One reusable card/game engine may power both modes. Separation is enforced at the domain and authorization layers:
- separate card pools and visibility scopes;
- separate match queues/lobbies and rule configurations where needed;
- separate reward owners, inventories, liabilities, ledgers, and reports;
- tenant/merchant/branch authorization on every read and write;
- explicit consent and revocation rules for public card use;
- no implicit conversion of a store reward into an ARIXEN reward or vice versa.

## 5. Homepage and discovery

The homepage should make the two destinations obvious:
1. **Global Arena** — public games and cross-industry card discovery.
2. **Business Mall** — individual merchant storefronts and their dedicated games/rewards.

A discovery feed can show random cards from all industries, trending cards, and optionally personalized cards. It must:
- show only public/approved cards;
- avoid excessive repetition;
- prevent one industry from monopolizing the feed;
- distinguish organic discovery from paid promotion;
- label sponsored cards/placements clearly;
- respect merchant and card visibility permissions.

A user's private collection and match history should remain separate from public discovery.

## 6. Daily Prize Campaign — merchant-funded daily prize pool

### 6.1 Concept

Introduce a daily opt-in campaign through which merchants can announce and submit prizes for a particular day. ARIXEN sends participating merchants a daily notice such as: **“Register a prize for today's campaign.”**

Approved prizes are pooled for the day's eligible Global Arena promotions/games. Winners may receive prizes from participating stores. In return, the prize-donating merchant receives increased, clearly defined promotional exposure during that campaign day.

This is a commercial exchange: prize contribution earns promotional inventory according to published rules. It is not an unlimited promise of impressions, clicks, sales, or guaranteed customer visits.

### 6.2 Merchant submission fields

The merchant submission workflow should capture at least:
- merchant and authorized account;
- prize title, description, image, category, and quantity;
- stated value or value band, currency, and any restrictions;
- eligible date and campaign time window/time zone;
- eligible branches or explicitly shared branch group;
- redemption instructions and required booking/order steps;
- expiry date and claim deadline;
- stock/capacity confirmation and allocation limit;
- terms, exclusions, blackout dates, and any minimum purchase condition;
- contact/escalation details;
- permission scope: daily Global Arena prize, store-only prize, or both as separate explicitly configured offers;
- approval status and evidence/record of merchant authorization.

A store-only reward must not enter the Global Arena prize pool merely because it was submitted in the merchant panel. Global participation requires explicit opt-in and approval.

### 6.3 Campaign workflow

1. **Daily notification:** notify eligible merchant admins that the submission window is open. Support configurable lead time, deadline, time zone, and reminder policy.
2. **Submission:** merchant registers prize quantity, terms, branches, value, and campaign scope.
3. **Validation/moderation:** check merchant status, authorization, completeness, prize availability, policy compliance, and campaign capacity. Reject, request correction, or approve; never silently publish.
4. **Daily pool assembly:** only approved, available, explicitly Global-Arena-eligible prizes are added to the day's pool.
5. **Game allocation:** eligible games draw from the approved pool under configured allocation and fairness rules. The system must prevent overspending/over-allocation and reserve stock atomically.
6. **Winner determination:** follow the game mode's published rules. Skill-based wins must be determined by validated game results; chance-based draws must use an auditable server-side random process and clear eligibility rules. Do not disguise a random draw as a skill result.
7. **Reward issuance:** create a unique claim/reward record, notify the winner, and show the terms, expiry, and redemption location.
8. **Redemption:** validate the unique QR/code server-side, check merchant/branch scope, expiry, status, and single-use condition; record redemption and prevent replay/double use.
9. **Campaign close and reporting:** reconcile submitted, approved, reserved, awarded, claimed, expired, cancelled, and redeemed quantities; provide merchant and ARIXEN reports.

### 6.4 Advertising exposure in exchange for prizes

A participating merchant receives increased promotion on the campaign day. Candidate placements:
- sponsored prize card in the reward reveal;
- in-world brand placement/signage where appropriate;
- game lobby or campaign hub;
- start/result screens;
- approved between-round/level placements with frequency caps;
- sponsored daily event listing;
- merchant storefront entry point.

Exposure must be measurable and bounded. Define impression, unique reach, click, storefront visit, claim, and redemption separately. Do not promise sales or a fixed number of impressions unless inventory and traffic support it.

### 6.5 Fair exposure allocation

Create a transparent **Daily Sponsor Exposure Score** or equivalent policy. Candidate inputs:
- number of approved prizes;
- total declared prize value (with safeguards against inflated values);
- actual available quantity;
- campaign eligibility and fulfillment reliability;
- available advertising inventory and campaign budget.

Do not let a merchant buy or earn unlimited repetition. Enforce per-user, per-session, per-game, and per-placement frequency caps; rotate eligible sponsors; apply category diversity and fairness rules; and reserve premium placements for explicitly defined sponsorship tiers.

Illustrative commercial tiers (not final prices or guaranteed inventory):
- **Prize Contributor:** contributes prizes and receives baseline campaign exposure.
- **Daily Sponsor:** contributes a larger/stronger prize allocation and receives enhanced exposure.
- **Featured Daily Sponsor:** receives a defined premium placement package across selected games/locations.

A paid upgrade may be offered separately, but prize contribution alone must not imply guaranteed reach or sales.

### 6.6 Separate reward ownership and accounting

Keep at least these reward domains distinct:
- ARIXEN-funded Global Arena prizes;
- merchant-funded Global Arena prizes explicitly donated/authorized for public campaign use;
- merchant-owned Business Mall/store-specific prizes.

Each reward record must identify its legal/commercial owner, funding source, merchant, campaign, eligible branches, quantity, status, and liability/fulfillment responsibility. Do not mix these inventories or ledgers.

### 6.7 Abuse, safety, and trust controls

- merchant verification and authorized submission permissions;
- prize stock reservation and cancellation rules;
- server-side winner/result validation;
- auditable random draw when chance is used;
- unique, unguessable, single-use reward codes/QR;
- branch and expiry validation;
- duplicate-account, bot, collusion, and suspicious-redemption monitoring;
- dispute and support workflow;
- transparent terms and winner notifications;
- privacy-minimizing analytics;
- campaign pause/kill switch if a merchant cannot fulfill prizes;
- no false claim that a prize is guaranteed until inventory is approved and reserved.

## 7. Relationship between cards and daily prizes

Cards and prizes are related but not interchangeable:
- A collectible card may be a gameplay asset, a collection item, or a sponsored discovery item.
- A prize is a separately governed reward entitlement with owner, quantity, terms, expiry, and redemption status.
- Winning a card does not automatically mean winning a physical prize unless the card's explicit rules say so.
- A sponsored card may promote a merchant, but it must be labeled and authorized.
- Global Arena prize rewards and Business Mall rewards remain separate even if both are represented visually by cards.

## 8. Suggested Game Center Panel modules

1. Universal Card Catalog and Frame/Rarity Registry.
2. Industry and Album Management.
3. Card Attributes and Balance Configuration.
4. Card Visibility, Consent, and Public Pool Approval.
5. Global Arena Configuration and Match Operations.
6. Business Mall Merchant Rooms.
7. Merchant/Branch Card Pools and Store Challenges.
8. Daily Prize Campaign Scheduler and Notification Queue.
9. Merchant Prize Submission and Moderation.
10. Global Prize Pool, Inventory Reservation, and Allocation.
11. Sponsor Exposure Inventory, Frequency Caps, and Rotation.
12. Winner/Reward Issuance, QR/Code Redemption, and Audit.
13. Campaign Analytics and Merchant Reports.
14. Abuse, Disputes, and Fulfillment Monitoring.

## 9. Phased implementation plan — build step by step

Do not attempt the entire ecosystem in one build. Deliver thin, testable vertical slices.

### Phase 0 — repository and product audit
- inspect current Game Center repository, master brief, existing code, assets, routes, schemas, and deployment constraints;
- identify what is real, what is placeholder, and what is only documented;
- preserve existing working code and user assets;
- produce a gap list and implementation plan before changing architecture.

### Phase 1 — foundation and data boundaries
- define merchant, branch, player, card, album, card pool, campaign, prize, reward, and redemption entities;
- define tenant isolation and ownership rules;
- version API/data contracts;
- create migrations and seed data;
- add automated tests for cross-merchant access denial and branch scope.

### Phase 2 — card catalog and collections
- implement universal frame/rareness registry and immutable rarity colors;
- industry albums, card metadata, attributes, visibility scopes, and player collections;
- preserve existing frame assets and connect them through explicit asset manifests;
- test public/private visibility and collection ownership.

### Phase 3 — first online card game
- choose one small, complete card duel mode;
- server-authoritative turns, legal move validation, match state, score, timeout, and result;
- build basic match history and anti-cheat checks;
- do not add multiple game modes before the first one passes acceptance tests.

### Phase 4 — Global Arena and Business Mall separation
- deliver Global Arena with an explicitly approved public card pool and ARIXEN-owned test rewards;
- deliver one merchant room with private cards and a branch-scoped test reward;
- prove that neither cards nor rewards cross the boundary;
- then scale to additional merchants and branches.

### Phase 5 — daily prize MVP
- merchant opt-in and prize submission;
- admin review/approval;
- daily campaign scheduler and notifications;
- approved prize pool and safe inventory reservation;
- one simple winner allocation flow;
- unique claim code and server-validated single-use redemption;
- basic sponsor exposure placement and frequency caps;
- merchant report for impressions/clicks/awards/redemptions.

### Phase 6 — expansion and monetization
- additional game modes and industry-specific attribute balancing;
- sponsor tiers and paid placement packages;
- automated rotation and campaign optimization;
- more detailed analytics, anti-fraud, dispute and fulfillment tooling;
- only add paid or external dependencies if a free/self-hosted alternative is insufficient and the user approves.

## 10. MVP acceptance criteria

The first release is not accepted unless:
- the five universal rarity colors remain consistent across all industries;
- a merchant-only card is invisible to Global Arena without explicit authorization;
- Global Arena and Business Mall have separate card pools and reward ownership;
- a store prize cannot be redeemed at another merchant;
- a branch-scoped prize cannot be redeemed at an unauthorized branch;
- a prize cannot be awarded beyond approved/reserved quantity;
- duplicate QR/code redemption is rejected;
- game outcomes are validated server-side;
- advertising frequency caps work;
- reports distinguish impressions, clicks, claims, awards, and redemptions;
- the system remains usable on mobile and does not require paid AI APIs;
- actual implementation and test evidence are recorded separately from product decisions.

## 11. Commercial principle and user's stated priority

The user has explicitly stated that they urgently need income. The implementation plan must therefore prioritize a small, sellable, demonstrable product rather than a huge platform that takes months before any revenue is possible.

Recommended commercial-first sequence:
1. Make one complete merchant campaign workflow demonstrable.
2. Offer a founding-merchant pilot with a limited number of verified participating businesses.
3. Start with one simple game/one reward type/one redemption flow.
4. Measure real merchant interest, player participation, fulfillment cost, and sponsor exposure.
5. Expand only after the pilot demonstrates demand.

This is a product strategy, not a promise of revenue. Do not imply that building software alone guarantees income. Keep the first pilot operationally small and avoid taking money for prize fulfillment or advertising reach that cannot yet be delivered.

## 12. Status and truthfulness

This document records decisions and a proposed phased plan only. It does not claim that any of the modules, campaigns, games, notifications, integrations, databases, or redemption flows are implemented. Every implementation phase must record changed files, commit IDs, tests actually run, test results, and known limitations.
