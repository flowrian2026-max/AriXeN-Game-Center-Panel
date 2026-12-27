# ARIXEN GAME CENTER PANEL
## Master Product & Technical Brief — V1.0
**Project repository:** https://github.com/flowrian2026-max/AriXeN-Game-Center-Panel  
**Primary branch:** main  
**Status:** Product definition / architecture brief; implementation not yet verified.

---

## 1. Product definition

ARIXEN GAME CENTER PANEL is the independent administration platform for the ARIXEN gaming and entertainment ecosystem. It manages public games, game halls, selectable worlds and themes, advertising inventory, sponsors, business storefronts inside ARIXEN WORLD, branches, brand-specific challenges, rewards, player progression, and operational reporting.

It is NOT ARIXEN GENERAL ADMIN.

### Explicit boundary with ARIXEN GENERAL ADMIN

ARIXEN GENERAL ADMIN is a reusable admin-panel foundation used to create a separate admin panel for each website customer. It contains common website/business capabilities and is customized by industry through modules, fields, workflows, permissions, and visual themes. It is not a central controller for all customer websites.

ARIXEN GAME CENTER PANEL is a separate product for operating the ARIXEN games and entertainment ecosystem. It has its own domain model, admin users, permissions, APIs, and operational workflows. Any future integration with other ARIXEN products must be explicit, limited, and API-based; the products must not be merged.

---

## 2. Ecosystem model

The player-facing ecosystem has distinct but connected areas:

1. **ARIXEN GAME CENTER** — public game halls and shared games.
2. **ARIXEN WORLDS** — selectable themed worlds for games that support them.
3. **ARIXEN BUSINESS MALL** — independent virtual storefronts for merchants and their branches.
4. **ARIXEN BRAND GAMES** — merchant-specific games, challenges, and reward experiences.

The admin panel manages these areas without turning them into one undifferentiated experience.

## 3. Public Game Center

The Game Center hosts games available to the general player community. Initial candidate catalog:

- Ludo (Manch)
- Bingo / Daberna
- Backgammon
- Match-3
- CTR / Kart Racing
- Runner games
- Puzzle and memory games
- Skill and short-session arcade games
- Additional games added through a controlled catalog process

Each game has its own rules, mechanics, release version, assets, supported devices, progression rules, scoring, player-facing presentation, and operational status.

A shared game may have multiple merchants advertising within it. The game itself does not become owned by one merchant merely because that merchant buys an advertising placement.

## 4. Shared games, themes, and merchant campaigns

A game such as CTR should have one reusable core game implementation, with selectable themed worlds such as:

- Fast Food World
- Fashion World
- Beauty World
- Jewelry World
- Restaurant World
- Seasonal or event worlds
- Sponsored worlds

Players choose among available worlds; they should not be forced into a single industry theme for an entire month. Campaign periods and seasonal promotions can still exist, but should not remove player choice or permanently lock the game to one sponsor.

The game engine, theme configuration, merchant campaign, reward inventory, and analytics must be separate concepts. A new theme should not require forking the game mechanics.

## 5. Advertising across shared games

Games such as Ludo, Bingo, Backgammon, and Match-3 can provide advertising placements that are available to multiple industries. Example placement types:

- Environmental signage, billboards, or branded objects
- Lobby or game-selection placements
- Start and result screens
- Between-round or between-level cards, with frequency controls
- Sponsored rewards and prize cards
- Optional branded events or tournaments

Advertising must be configurable by game, placement, campaign, merchant, schedule, geography where appropriate, and frequency cap. Ads must not unfairly interrupt or compromise core gameplay. The player should be able to understand when content is sponsored.

A sponsor buying a placement in a shared game does not receive ownership of that game or access to other merchants' data.

## 6. Business Mall and independent storefronts

Every participating business can have its own virtual storefront, independent from its advertising placements in shared games.

A storefront may contain:

- Brand profile, logo, identity, and media
- Industry/category
- Products and/or services
- Offers and promotions
- Contact, social, booking, ordering, or website links
- Store-specific activities and challenges
- Branch directory and branch-specific information

A merchant can purchase advertising without buying a storefront, and can operate a storefront without sponsoring a public game. Packages may bundle these services, but the product model must keep them distinct.

## 7. Multi-branch business model

A brand can own multiple branches. Example:

**Sadaf Nail Studio**
- Shiraz branch
- Tehran branch
- Isfahan branch

Each branch has its own address, contact information, services, availability, offers, reward allocation, redemption rules, and branch-level reporting.

Brand-level managers may view authorized consolidated information. Branch managers must only access the branches and data explicitly assigned to them. A player may discover or visit a branch relevant to their location; branch discovery must not imply that all branches share the same reward inventory.

## 8. Merchant-specific games and challenges

A merchant may offer a private or branded mini-game/challenge from its storefront. Examples:

- Nail design challenge for a nail studio
- Burger assembly challenge for a fast-food business
- Styling challenge for a boutique
- Product discovery challenge for a retailer

These experiences can reuse shared game frameworks where appropriate, but must support merchant-specific configuration, branding, scoring rules, reward terms, and analytics. Truly bespoke game development is a separate premium service and should not be confused with configuring a reusable game template.

## 9. Rewards, coupons, and redemption

Reward capabilities:

- Reward definitions and eligibility rules
- Points, score thresholds, or challenge completion criteria
- Start/end dates and terms
- Merchant and branch assignment
- Per-branch quantity or redemption limits
- Unique coupon or QR issuance
- Server-side validation and one-time redemption
- Revocation, expiry, and audit history
- Reports for issued, claimed, redeemed, expired, and rejected rewards

Example: a player completes a nail challenge inside Sadaf's Shiraz storefront and receives a reward valid only at the Shiraz branch. A Tehran branch reward must remain separate unless the merchant explicitly configures a shared offer.

Never trust client-side game state alone to grant a valuable reward. Validate eligibility and redemption server-side, use unguessable tokens, and make redemption idempotent.

## 10. Player identity and progression

The ecosystem may provide a shared player identity across public games and storefront experiences, subject to privacy and account controls.

Potential capabilities:

- Player profile and preferences
- Game history
- Levels, achievements, and progression
- Leaderboards and tournaments
- Reward wallet/history
- Saved items or collections where relevant
- Friends and multiplayer invitations, where supported

Progression and monetization must avoid unfair pay-to-win mechanics. The admin must expose clear rules and audit-sensitive changes.

## 11. Advertising and commercial management

The panel should manage:

- Merchants and sponsors
- Campaigns and campaign schedules
- Game/world/placement targeting
- Creative assets and approval status
- Sponsorship tiers
- Industry-wide or shared campaigns
- Individual merchant campaigns
- Budgets, invoices, and payment status when the financial module is introduced
- Campaign delivery and performance reporting

Possible commercial products include:
1. Advertising placements in shared games.
2. Sponsorship of a game, event, or themed world.
3. Virtual storefront subscription/space.
4. Merchant-specific challenges.
5. Bespoke game development and support.

Do not promise impressions, conversions, or revenue before measurement definitions and pilot evidence exist.

## 12. Visual direction

ARIXEN does not enforce one identical art style across all games. It uses a family of quality-controlled visual directions:

### A. Premium Stylized 3D
For fashion, beauty, jewelry, boutiques, premium salons, and luxury environments. Mature, polished, detailed, and high-quality; not childish.

### B. Stylized Arcade 3D
For CTR/kart racing, runners, fast-paced arcade games, and playful branded experiences. It may be more colorful, exaggerated, and cartoon-influenced while remaining professionally art-directed and not automatically child-oriented.

### C. Competitive 3D
For Ludo, Bingo, Backgammon, strategy, puzzle, and competitive games. Clear, polished, readable, and appropriate to the game’s mood.

**Core rule:** visual style is selected per game and experience. A slightly cartoon-influenced arcade style is allowed; childish art direction is not the default. Quality, animation, materials, lighting, typography, and mobile readability must remain professional.

## 13. Asset library and content operations

Manage reusable and game-specific assets:

- 2D/3D characters and animations
- GLB/GLTF and other supported model formats
- Environments, props, vehicles, and products
- Textures, materials, audio, and visual effects
- UI graphics, icons, logos, and campaign creatives
- Game thumbnails, screenshots, and promotional media

Asset metadata should include ownership/licensing, format, dimensions, file size, optimization status, supported game/theme, version, and publication state. Prefer local/self-hosted assets and graceful fallbacks.

## 14. Admin roles and tenant isolation

Potential roles:

- Platform Owner / Super Admin
- Game Operations Admin
- Game Content Manager
- Advertising Operations Manager
- Merchant / Brand Owner
- Brand Manager
- Branch Manager
- Campaign Analyst / Read-only Analyst
- Reward Redemption Staff

Permissions must be scoped by resource and tenant. A merchant must never read or modify another merchant's campaigns, assets, reward inventory, player-level data, or reports. Branch managers must be scoped to assigned branches. Sensitive actions must be logged.

## 15. Dashboard and analytics

Platform-level dashboards may include:

- Registered and active players
- Game launches and completed sessions
- Game popularity and retention
- Theme/world selection
- Campaign delivery by placement
- Sponsor and merchant performance
- Storefront visits and engagement
- Challenge participation
- Rewards issued and redeemed
- Branch-level performance
- Revenue by product line, once reliable financial records exist

Metrics must distinguish impressions, clicks, destination opens, coupon claims, redemptions, and verified purchases. A click or coupon claim is not proof of a sale.

## 16. Technical architecture principles

- Modular, API-first architecture.
- Separate domain modules for games, worlds/themes, advertising, merchants, branches, rewards, players, assets, and reporting.
- Shared game runtime contracts where useful; independent game mechanics where necessary.
- Tenant isolation enforced server-side, not merely by UI filtering.
- Versioned APIs and configuration schemas.
- Mobile-first responsive admin and player experiences; PWA support where appropriate.
- Persian/RTL support alongside future localization.
- Self-hostable and compatible with practical hosting constraints, including Iranian hosting environments.
- No mandatory paid AI API or paid third-party runtime dependency.
- Offline/fallback behavior for non-critical advertising assets so a network outage does not break gameplay.
- Backups, audit logs, observability, and migration strategy before production launch.

Do not choose a database, framework, or hosting topology solely from this brief; inspect existing ARIXEN code and constraints before finalizing the implementation stack.

## 17. Relationship to other ARIXEN products

- **ARIXEN GENERAL ADMIN:** reusable foundation for building a separate admin panel for each website customer, with shared website capabilities and industry-specific customization. Not a central website-control panel.
- **ARIXEN PLAY ADMIN / this repository:** administration product for games, game halls, worlds, advertising, merchant storefronts inside the game ecosystem, branches, and rewards.
- **ARIXEN FASHION:** a distinct fashion experience/product direction; may integrate as a game/world or storefront experience through explicit contracts, but is not the same as this admin panel.
- Other ARIXEN products remain separate unless an explicit integration is designed.

## 18. Delivery roadmap

### Phase 0 — Discovery and domain contracts
- Inspect existing game repositories and assets.
- Inventory actual game implementations and their maturity.
- Define game, theme, placement, merchant, branch, campaign, reward, and player contracts.
- Define role/permission matrix and tenant boundaries.

### Phase 1 — Admin foundation
- Authentication and roles
- Navigation and dashboard shell
- Audit log
- Game catalog and game status/version management
- Asset library foundation

### Phase 2 — Game Center operations
- Public game catalog
- Game halls and categories
- Theme/world catalog and player selection availability
- Game configuration and release controls

### Phase 3 — Advertising operations
- Merchant/sponsor profiles
- Placement inventory
- Campaign builder and scheduling
- Creative approval
- Delivery and performance events

### Phase 4 — Business Mall
- Brand profiles and storefront configuration
- Products/services/offers
- Branches and branch managers
- Storefront publication and discovery

### Phase 5 — Brand Games and rewards
- Merchant challenge configuration
- Reward issuance
- Coupon/QR validation and redemption
- Branch-specific reward inventory
- Audit and reporting

### Phase 6 — Commercial operations and scale
- Subscription and package management
- Billing/invoicing integration where feasible
- Advanced analytics
- Tournament and multiplayer operations
- Additional games and world templates

## 19. Initial acceptance criteria

The first release is not complete merely because a dashboard UI exists. It must demonstrate:

1. Admin can create and manage a game catalog entry with status/version metadata.
2. Admin can create a theme for a reusable game without duplicating game mechanics.
3. Player-facing configuration can expose multiple available themes and allow player choice.
4. Admin can define a placement and assign campaigns to it.
5. Two merchants' data, assets, reports, and rewards remain isolated.
6. A brand can have multiple branches with scoped managers.
7. A reward can be issued and redeemed only under valid server-side rules and cannot be redeemed twice.
8. Disabling a campaign or losing its creative asset does not crash the game.
9. Admin works on mobile viewport and supports Persian RTL.
10. Critical actions are auditable.

## 20. Current status and truthfulness rule

This document records the product brief and proposed architecture only. It does not mean the admin application, APIs, database, authentication, game integrations, advertising delivery, reward validation, or mobile behavior have already been implemented or tested. Every future progress report must separate:
- documented decisions,
- code implemented,
- tests executed,
- behavior verified in a running environment,
- and outstanding work.
