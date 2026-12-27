# ARIXEN GAME CENTER PANEL
## Master Product & Technical Brief — V1.0

## 1. Product definition

ARIXEN GAME CENTER PANEL is the independent administration platform for the ARIXEN gaming and entertainment ecosystem. It manages public games, game worlds and themes, advertising inventory, sponsors, business profiles, virtual stores, branches, brand campaigns, challenges, rewards, players, and reporting.

This project is separate from ARIXEN GENERAL ADMIN. GENERAL ADMIN is a reusable foundation for building customized administration panels for individual customer websites. It is not a central controller for customer websites and is not the administration panel for ARIXEN games.

## 2. Product boundaries

The platform contains four connected but separately manageable product areas:

1. **ARIXEN GAME CENTER** — the public catalog and halls for shared games.
2. **ARIXEN WORLDS** — selectable worlds, environments, seasons, and themes within supported games.
3. **ARIXEN BUSINESS MALL** — independent business storefronts and branch experiences inside the ARIXEN world.
4. **ARIXEN BRAND GAMES** — sponsored challenges and bespoke or configurable games for individual businesses.

The admin panel manages these areas without merging their underlying game logic or business data.

## 3. Shared public Game Center

Players can choose from a catalog of public games. Initial candidates include:

- Ludo
- Bingo / Debarna
- Backgammon
- Match-3
- CTR / kart racing
- Runner games
- Puzzle and memory games
- Skill and casual competitive games

Each game has its own rules, game logic, release version, configuration, progression, scoring, player history, and analytics. New game types must be addable without rewriting the entire platform.

## 4. Game worlds and selectable themes

A game may support multiple selectable themes. For example, CTR may offer:

- Fast Food World
- Fashion World
- Beauty World
- Jewelry World
- Restaurant World
- Seasonal and event worlds
- Sponsored worlds

Players should be able to choose among available worlds rather than being forced into one monthly theme. A seasonal or sponsored world may be highlighted for a limited period while other available worlds remain accessible.

Themes should be data/configuration and asset driven wherever practical. Changing a theme must not require forking or rebuilding the core game logic.

## 5. Visual direction

ARIXEN does not impose one identical art style on every game. The approved visual system supports three quality-controlled families:

1. **Premium Stylized 3D** — luxury fashion, beauty, jewelry, boutiques, salons, and premium brand experiences.
2. **Stylized Arcade 3D** — CTR, runners, fast-paced racing, and playful/fantastical experiences.
3. **Competitive 3D** — Ludo, Bingo, Backgammon, strategy, board, and competitive games.

A more stylized or cartoon-influenced treatment is allowed when it fits the game, but must not become cheap, low-quality, or unintentionally childish. Each game retains an art direction appropriate to its audience and mechanics.

## 6. Advertising inventory and sponsorship

Public games such as Ludo, Bingo, Match-3, and Backgammon can provide reusable advertising placements for businesses across industries. Advertising is distinct from ownership of a game or a storefront.

Placement types may include:

- In-world billboards and environmental signage
- Game lobby and start-screen placements
- Interstitial placements between rounds or stages, with frequency controls
- Sponsored cards and branded content
- Sponsored rewards
- Result-screen offers
- World or season sponsorship
- Category or campaign sponsorship

The system must support multiple advertisers at once, with independent campaign settings, schedules, budgets/pricing records, creative assets, destination links, and performance reports. Ad frequency and placement rules must protect gameplay quality.

## 7. Campaign and seasonal sponsorship model

Support:
- One lead sponsor for a world or season
- Multiple participating brand partners
- Individual campaign placements inside shared games
- Private campaigns for one business
- Category-based campaigns
- Scheduled and event-based campaigns

A campaign involving several businesses must preserve each business's separate offer, destination, attribution, and analytics. A shared theme must not merge merchant data.

## 8. Business Mall and independent storefronts

Each participating business can have its own storefront/profile inside the ARIXEN Business Mall, independent of its advertising placements in public games.

A storefront may contain:
- Brand name, identity, logo, and media
- Industry/category
- Description and contact channels
- Social links and external destinations
- Products and/or services
- Offers and promotions
- Booking or order links where applicable
- Store-specific challenges and rewards
- Branch directory and branch details

A business does not need to purchase a bespoke game in order to have a storefront or advertise in public games.

## 9. Brand and branch hierarchy

Support a hierarchy such as:

**Brand → Branches → Branch Managers**

A brand may operate multiple branches in different cities. Each branch has its own permitted address/location, contact details, services, availability, offers, reward allocation, redemption history, and local reporting.

Brand-level administrators may view permitted consolidated reports. Branch managers must only access the branches and data assigned to them. Branch-specific rewards must not be redeemable at another branch unless the campaign explicitly allows it.

## 10. Brand Games and business-specific challenges

Businesses may run a challenge or game experience associated with their storefront or campaign. Examples:

- Nail design challenge for a nail studio
- Burger assembly challenge for a fast-food business
- Styling challenge for a boutique
- Product discovery challenge for a retailer

Where possible, configurable experiences should reuse shared game modules and assets. Bespoke game development remains a separate premium service and must not force a fork of the shared game platform.

## 11. Rewards, vouchers, and redemption

Support:
- Reward definitions and eligibility rules
- Points, score, completion, or campaign-based qualification
- Validity dates and usage limits
- Brand and branch restrictions
- Unique voucher/code or QR issuance
- Server-side validation and one-time redemption
- Revocation and expiration
- Issued, claimed, redeemed, expired, and revoked reporting

A reward must be associated with its issuing business/campaign and, where relevant, a specific branch. Redemption must be validated by the platform, not trusted solely to client-side game code.

## 12. Player accounts and progression

Manage player identity and profile, consent/preferences, game history, scores, progression, achievements, leaderboards, campaign participation, and reward history.

Shared account services may support multiple games, but each game retains its own rules and game-state model. Competitive systems must avoid unfair pay-to-win advantages and must provide appropriate anti-abuse controls.

## 13. Asset library and game content

Provide an asset library for approved reusable content:

- 2D images, icons, banners, and video
- 3D models and GLB assets
- Characters, rigs, and animations
- Environments, props, and materials
- Audio, music, and effects
- Game items, skins, and theme packs
- Advertising creatives

Track asset ownership/source, license/usage rights, file type, size, dimensions, version, approval status, and where the asset is used. Optimize delivery for mobile devices and avoid unnecessary large downloads.

## 14. Admin roles and security

Provide role-based access for platform operators, game managers, campaign/advertising managers, business owners, brand administrators, branch managers, support staff, and reporting-only users.

Requirements:
- Tenant and branch data isolation
- Least-privilege permissions
- Audit trail for important administrative actions
- Secure authentication and session handling
- Server-side validation of scores, rewards, and redemptions
- Rate limiting and abuse prevention
- Protection of player and business data
- Campaign approval and publication workflow

## 15. Analytics and reporting

Platform-wide and scoped reporting should include:
- Registered and active players
- Game starts, completions, retention, and session duration
- Game and world popularity
- Campaign impressions and interactions
- Sponsor and advertiser performance
- Storefront visits and outbound actions
- Challenge participation and completion
- Rewards issued and redeemed
- Branch-level activity
- Revenue by product line, game, campaign, and business

Reports must respect tenant permissions and distinguish measured data from estimates.

## 16. Commercial model

The platform may support separate revenue lines:
- Advertising placements in shared games
- World and season sponsorship
- Business Mall storefront subscriptions/rentals
- Sponsored challenges
- Bespoke game development and maintenance
- Optional premium game content or permitted virtual items

Pricing, invoicing, payment integration, and commissions should be configurable and introduced in phases. Do not assume paid external APIs are required for the core platform.

## 17. Technical principles and constraints

- Modular, extensible architecture
- Mobile-first administration and player experiences; PWA support where appropriate
- Persian language and RTL support, with localization capability
- Hosting compatibility with Iranian infrastructure
- No mandatory paid AI APIs or paid third-party APIs for core operation
- Game clients may use different engines; the admin platform should integrate through documented APIs/contracts
- Separate game logic from theme/configuration and campaign data
- Server-authoritative scoring, reward issuance, and redemption
- Asset optimization, caching, and progressive loading
- Backups, observability, error reporting, and migration strategy
- Documented API contracts and versioning

## 18. Relationship to other ARIXEN projects

**ARIXEN GENERAL ADMIN** is a separate reusable admin-panel foundation for customer websites. It provides common website-admin capabilities and allows each customer panel to be customized by industry, modules, workflows, fields, and visual theme. It is not a central site-control dashboard.

**ARIXEN GAME CENTER PANEL** is the separate admin product for the ARIXEN game and entertainment ecosystem.

If a business also has a customer website administered through a panel built on GENERAL ADMIN, the two systems may exchange explicitly permitted data through documented integrations. They must not be merged into one admin product or share unrestricted databases.

## 19. Delivery roadmap

### Phase 1 — Foundation
- Product architecture and domain model
- Authentication, roles, permissions, and audit log
- Admin shell, navigation, dashboard
- Game catalog and game configuration
- Asset library foundation

### Phase 2 — Shared Game Center
- Public game catalog management
- Initial game integrations
- Game versions, release states, and configuration
- Player profiles and game analytics

### Phase 3 — Worlds and themes
- World/theme catalog
- CTR theme selection and configuration
- Asset packs and seasonal scheduling
- Player-facing world selection support

### Phase 4 — Advertising
- Advertiser and campaign management
- Placement inventory and scheduling
- Sponsorship tiers and multi-brand campaigns
- Impression/interaction reporting

### Phase 5 — Business Mall
- Business profiles and storefronts
- Brand/branch hierarchy
- Branch managers and access control
- Products/services and offers

### Phase 6 — Rewards and Brand Games
- Challenge configuration
- Reward rules and voucher/QR validation
- Branch redemption workflow
- Configurable brand games and bespoke-game integration

### Phase 7 — Commercial operations
- Subscription and billing records
- Revenue and campaign reporting
- Support and operational tools
- Scale, performance, and security hardening

## 20. Product acceptance principles

The platform is successful when:
- A new game can be registered and managed without redesigning the admin.
- A game can expose multiple selectable themes without duplicating its core logic.
- Multiple businesses can advertise in shared games while retaining separate campaigns and reports.
- Every business can maintain an independent storefront.
- A multi-branch brand can isolate branch operations and rewards.
- A player can discover public games, choose available worlds, visit storefronts, and participate in business-specific challenges.
- Reward issuance and redemption are securely validated.
- The system remains distinct from ARIXEN GENERAL ADMIN.

## Core product principle

ARIXEN GAME CENTER PANEL manages an extensible, multi-industry gaming and entertainment ecosystem. Shared games, selectable worlds, advertising placements, independent storefronts, branches, and brand-specific challenges are connected experiences, but remain separate modules with clear data ownership and permissions.
