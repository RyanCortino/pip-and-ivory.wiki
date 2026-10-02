# Pip & Ivory — Cosmetic Monetization GDD

## Overview & Principles

Pip & Ivory monetizes cosmetics only; nothing purchasable affects gameplay. The core loop is local and online multiplayer, casual and ranked, so cosmetics serve as identity and status.

- No pay-to-win: cosmetics change appearance, never rules or odds.
- No paid randomness: containers are earned through play, never sold or keyed.
- No FOMO: free banners are permanent, and retired banners return through shops and rotation.
- Mix-and-match: any owned cosmetics can be combined across banners.
- Narrow scope: three cosmetic categories (domino sets, board skins, stickers) keep content cost low.

## Currencies

Three currencies form a ladder: Play Marks for everyday spending, Honors for banner unlocks and prestige, Keystones for money-backed purchases.

| Currency | Role | Earned from | Spent on |
| --- | --- | --- | --- |
| Play Marks | Standard | Matches, weekly challenges | Past-banner cosmetics in The Marketplace |
| Honors | Special | Ranked placement, achievements, event and featured-collection challenges, container payouts | Free banners (300 each), The Honors Gallery |
| Keystones | Premium | Real-money bundles; rare login and event bonuses | Paid banners (1100 each), premium cosmetics in The Keystones Vault |

**Initial earning values (to tune in playtests):**

- Play Marks: casual win 75, casual loss 40, ranked win 120, ranked loss 70, local session 50, weekly challenge 150–200.
- Honors: ranked season placement 150–500 (Top 100 one-time 1000), season participation 50, achievements 100–200, event challenges 150–300, featured-collection challenges 30 each.
- Keystones: bundles of $4.99 = 500, $9.99 = 1100, $19.99 = 2500, $49.99 = 6500. Free sources are about 200 per season (login bonus) and 100–200 per major event, 1–2 events per year.

Keystones never buy containers.

## Cosmetics & Banners

Cosmetics come in three categories, grouped into themed banners that run concurrently, in the style of Helldivers 2 Warbonds.

- **Domino sets:** the most visible cosmetic; Standard and Premium (animated) variants.
- **Board skins:** the play environment; Standard and Premium variants.
- **Stickers:** 5–6 reaction stickers per set, sent to opponents during play; animated in the Premium tier.

|  | Free banner | Paid banner |
| --- | --- | --- |
| Cost | 300 Honors | 1100 Keystones (about $9.99) |
| Domino set | Standard | Premium animated version plus one exclusive set |
| Board skin | Standard | Premium |
| Stickers | Standard set | Premium animated set |
| Title | Text-only title | Exclusive text-only title |
| Bonus | None | 300 Honors and 200 Play Marks |

Paid-banner exclusives are banner-only and never drop from containers. Free banners are permanent.

## Shops

Each currency has its own shop, which keeps spending paths clear.

| Shop | Currency | Contents | Rotation |
| --- | --- | --- | --- |
| The Marketplace | Play Marks | Past-banner sets, boards, and sticker sets | Every 2 weeks |
| The Honors Gallery | Honors | Prestige cosmetics, earned-only items | Every 4 weeks |
| The Keystones Vault | Keystones | Current and recent banners, premium cosmetics, limited releases | Banners always available |

Initial price ranges per individual item: 150–500 Play Marks, 150–400 Honors, 200–400 Keystones.

## Containers

Containers are earned through play and opened for a random cosmetic. They are never sold, keyed, or purchasable with Keystones.

| Container | Earned from | Pool |
| --- | --- | --- |
| Pip Pouch | Each completed weekly challenge | All collections, equal weight |
| Ivory Case | Every 10 ranked matches played, with a weekly cap | All collections, plus small Honors payouts |
| Laurel Chest | End of ranked season, tiered by final rank | Guaranteed Epic or better, plus 100–300 Honors |

**Rarity mapping (Standard-tier items only):** Common is a single sticker, Uncommon a title, Rare a Standard board skin, Epic a Standard domino set.

| Result | Pip Pouch | Ivory Case |
| --- | --- | --- |
| Common sticker | 70% | 45% |
| Uncommon title | 20% | 20% |
| Rare board skin | 8% | 20% |
| Epic domino set | 2% | 10% |
| Honors (25–50) | — | 5% |

The Ivory Case guarantees a Rare or better on every 5th opening. The Laurel Chest has a chance at a Legendary at top ranks if that tier ships (see Open Questions).

**Collection challenges:** while a collection is featured, three themed challenges pay 30 Honors each (90 per collection, about 180 per quarter with two featured). They pay Honors directly; there are no collection-specific containers.

## Banner Roster & Rotation

Three banners are always available, two rotate each quarter, and one ranked banner refreshes each season.

| Banner | Theme | Availability |
| --- | --- | --- |
| Ivory Court | Luxury, marble and gold | Permanent, launch |
| Neon Genesis | Cyberpunk, arcade glow | Permanent, launch |
| Timber Lodge | Cozy cabin, hand-carved wood | Permanent, launch |
| Ranked Glory | Tournament prestige | Seasonal (about 4 months), earned through ranked |
| Starlight Observatory | Celestial, cosmic | Rotating |
| Zen Garden | Botanical, mindful | Rotating |
| Steampunk Foundry | Brass and Victorian industry | Rotating |
| Tropical Escape | Beach resort, sunset | Rotating |
| Noir Detective | 1940s mystery, speakeasy | Rotating |
| Retro Arcade Remastered | 80s/90s pixel arcade | Rotating |

Retired banners cycle back quarterly and stay purchasable as individual cosmetics in The Marketplace.

## Implementation Notes & Open Questions

**Implementation**

- Resolve container rolls server-side; the open command must be idempotent so a retry cannot produce a second roll.
- Keep pity counters on the player's progression state, not the client.
- Show odds and pool contents on the open screen.
- Banner purchase grants individual cosmetic ownership, so mix-and-match and shop purchases share one ownership model.

**Open questions**

- Duplicate handling: recommended is no duplicates until the pool is complete; the alternative converts duplicates to Play Marks by rarity.
- Legendary tier (premium variants of retired non-exclusive sets): recommended to hold until after launch.
- Weekly cap on Ivory Case openings: value not set.
- Regulatory review: confirm how target stores and regions treat earned random rewards before launch (not legal advice).
- Honors tuning: watch whether challenge payouts dilute the prestige of ranked Honors.
