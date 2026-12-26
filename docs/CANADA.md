# Canada profile

This fork is set up for a Canadian user holding **Amex Cobalt**, **Amex Platinum (Canada)** and a **TD First Class Travel Visa Infinite**. The upstream toolkit is US-centric (Chase, US Amex, Bilt, USD cents-per-point). This file says what changes. Anything marked UNVERIFIED must be checked on the issuer's page before you act on it.

Data last verified: 2026-12-25. Card fees, earn rates and transfer terms change. Re-verify before transferring points. Transfers cannot be reversed.

## Which currencies you have and where they can go

| Currency | Cards | Airline transfers | Hotel transfers |
|---|---|---|---|
| Amex Membership Rewards (Canada) | Cobalt, Platinum | Aeroplan 1:1, Flying Blue 1:1, British Airways Avios 1:1, Cathay Pacific Asia Miles 1000:750, Delta SkyMiles 1000:750 | Hilton Honors 1:1, Marriott Bonvoy 1000:1200, ALL Accor 1000:500 |
| TD Rewards Points | TD First Class Travel Visa Infinite | **None** | **None** |

Source for Amex Canada: Appendix 2 of the official *Membership Rewards Program Terms and Conditions* (Amex Bank of Canada, document code dated 10/26): `https://www.americanexpress.com/content/dam/amex/en-ca/benefits/rewards/membership-rewards/membership-rewards-terms-and-conditions.pdf`. Machine-readable copy: `data/transfer-partners.json` key `amex_mr_ca`.

Source for TD: the official *TD Rewards Program Terms and Conditions* PDF on td.com (read in full; it has no airline or hotel transfer option). Key `td_rewards`.

**The US entries in `data/transfer-partners.json` (`amex_mr`, `chase_ur`, `bilt`, and the rest) do not apply to you.** They differ: for example US Amex pays Hilton 1:2 and has many more airline partners, while Canadian Amex pays Hilton 1:1. Always use `amex_mr_ca`.

## How to use each currency

- **Amex MR (Canada):** the only one of your currencies that reaches airlines and hotels. Aeroplan 1:1 is the main use. Direct redemptions are fixed at 1,000 points = $10 on most rewards (1.0 cent per point), some at $7, so a transfer must beat 1 cent per point to be worth it.
- **TD Rewards:** redeem through Expedia For TD at 200 points = $1 (0.5 cent per point), or pay off past purchases. Other redemptions are only guaranteed at a minimum of 400 points = $1. Do not suggest a TD transfer to Aeroplan; it does not exist in the terms. Use these points for travel bought through Expedia For TD (where earn is also highest) or the best available cash-back style option. Do NOT confuse this card with the **TD Aeroplan Visa Infinite**, which earns Aeroplan points directly.

## Aeroplan facts verified on aircanada.com (2026-12-25)

- Air Canada flights are priced dynamically in points. Partner flights are a fixed price by distance.
- Air Canada awards: no airline surcharges, you pay taxes and third-party fees.
- Partner awards: a flat **$39 per ticket** partner booking fee (the page does not state the currency; assume CAD and confirm at booking), plus taxes and fees.
- Stopovers: 5,000 points per stopover, one per direction, up to 45 days, only in cities outside Canada and the US, booked through the Multi-city/Stopover option.
- Free cancellation within 24 hours of booking. Points do not expire while the account stays active (at least one accrual, redemption or conversion every 36 months).
- NOT verified on any official page: award holds, how many days ahead space is released, named price levels. Check the repo's older notes against aircanada.com.

## Cards (details in `data/canada-cards.json`)

- **Amex Cobalt** (about $191.88/yr): 5x eats and drinks, 3x streaming, 2x gas/transit/rideshare, 1x everything else including groceries. No lounge or hotel status.
- **Amex Platinum (Canada)** ($799/yr): 2x dining and travel, 1x everything else. $200 travel credit, Hilton/Marriott/Accor Gold, Fine Hotels + Resorts. The official page says complimentary lounge access becomes limited from 2027-01-01 unless you reach $20,000 annual spend. Re-verify lounge terms.
- **TD First Class Travel Visa Infinite** ($139/yr): 8 points per $1 on Expedia For TD travel, 6 on groceries/dining/transit, 4 on recurring bills and streaming, 2 on everything else. Official terms say the $100 TD Travel Credit is one credit on the first eligible Expedia For TD purchase of $500 or more.

Use the Canadian wallet with the best-card tool:

```bash
cp data/my-cards.canada.example.json data/my-cards.local.json   # gitignored
python3 scripts/best-card.py dining --table
```

The tool compares cards at their fixed redemption value (1.0 cent for Amex MR, 0.5 cent for TD Rewards). That undersells Amex MR when you transfer to Aeroplan; for award trips compute the value from the actual award.

## Skills that do not apply to a Canadian user

| Skill | Why |
|---|---|
| `chase-travel`, `amex-travel`, `bilt` | US issuer portals. The Amex Travel portal skill targets the US site. |
| `american-airlines`, `southwest` | US airline logins. Southwest is US-centric. Search works without a login, but do not provide credentials. |
| `ticketsatwork` | US corporate-perks portal. |
| `card-strategy`, `issuer-rules` data | US issuer rules (for example Chase 5/24). Canadian issuers have different rules and none are verified here. |
| Chase/Amex FHR/THC credit logic in `premium-hotels` | Amex Platinum Canada has Fine Hotels + Resorts and The Hotel Collection, but credit amounts differ and are in USD on the Canadian page. Verify on the Canadian page. |

These are left in the repo to keep merging with upstream easy. The agent instructions in `CLAUDE.md` tell it not to use them. Do not put bank or airline passwords into any of them.

## What works for Canada as is

`seats-aero` (Aeroplan, Flying Blue, Avios, Delta and the other programs you can reach), `duffel`, `ignav`, `awardwallet`, the no-key MCP servers (Skiplagged, Kiwi, Trivago, Ferryhopper, Airbnb), `alliances`, `cabin-codes`, `stopovers`, `round-the-world`, `award-sweet-spots`, `avios`, `flying-blue`.

## Still US or USD flavoured (verify, not yet converted)

- `data/points-valuations.json` market valuations are USD cents from US sources. Only the `amex_membership_rewards_ca` and `td_rewards` entries use official fixed Canadian redemption rates.
- Duffel and Ignav sample outputs are shown in USD. Whether a search returns CAD depends on the API request; UNVERIFIED here. Convert prices yourself and say which currency you used.
- `seats-aero` `max_fees` is in USD cents. The `transfer_partners` filter uses US card codes (such as `chaseus`, `amexus`); there is no verified Canadian code, so leave that filter off and check reachability against `amex_mr_ca` yourself.
- Transfer bonus data (`data/transfer-bonuses.json`) is from US programs. Amex Canada bonuses are not covered. Check Amex Canada's offers page.
- Hotel award data for Hilton, Marriott and Accor is program-level and applies to Canadians, but Amex Canada ratios above override the US ones.

## Home airports

Your home airport is not recorded in this repo. Tell the agent which airport you depart from (for example YYZ, YVR or YUL) in your first message, or add it to `CLAUDE.local.json`-style local notes that are not committed.
