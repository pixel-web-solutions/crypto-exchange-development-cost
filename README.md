# Crypto Exchange Development Cost: A Line-Item Reference (2026)

Crypto exchange development cost has two parts: the software build, which starts at about $5,000 for a configured white label spot exchange, and the running costs around it, such as licensing, liquidity, identity checks and audits, which often cost more than the build. This repo lists every line item, who sets its price, and what to ask before you sign.

The build figures here come from published vendor pricing by [Pixel Web Solutions' crypto exchange development team](https://www.pixelwebsolutions.com/crypto-exchange-development-services/?utm_source=github&utm_medium=parasite&utm_campaign=pixel-dec26&utm_content=day04-b). Regulator fees come from the regulators' own rulebooks. Where no public price exists, we say so and tell you what quote to get, rather than guess.

> Status: reviewed 1 December 2026. Fees and rules change often. Check each linked source before you budget.

## Table of contents

- [1. The short answer](#1-the-short-answer)
- [2. Build cost by route](#2-build-cost-by-route)
- [3. Costs outside the build](#3-costs-outside-the-build)
- [4. Published regulator fees](#4-published-regulator-fees)
- [5. Worked example: a Dubai spot exchange, year one](#5-worked-example-a-dubai-spot-exchange-year-one)
- [6. Budget template (YAML)](#6-budget-template-yaml)
- [7. How to pick a route](#7-how-to-pick-a-route)
- [8. Questions to ask any vendor](#8-questions-to-ask-any-vendor)
- [9. Contributing](#9-contributing)
- [10. License](#10-license)

## 1. The short answer

| Question | Answer |
|---|---|
| Cheapest credible build | A configured white label spot exchange, from $5,000 (published starting price) |
| Fastest launch | 8 to 12 weeks for a white label build |
| Most expensive route | A fully custom exchange, 9 to 18 months, priced on scope |
| Biggest hidden cost | Licensing and liquidity, which run every year, not once |
| Longest lead time | Licence and banking, often longer than the build itself |

## 2. Build cost by route

There are three common build routes. Each trades speed against control.

| Route | Typical time to launch | Published price | What you get |
|---|---|---|---|
| White label | 8 to 12 weeks | From $5,000 for a configured spot exchange with core trading | A pre-built core set up with your brand, fees, assets and providers |
| White label plus custom modules | 12 to 20 weeks | Quoted per module | The same core plus parts built for you, such as a risk engine or a regional payment rail |
| Fully custom | 9 to 18 months | Quoted per scope | Every part built to your design, including the matching engine |

What moves the build price up:

- **Exchange model.** Spot is cheapest. Derivatives need a risk and liquidation engine.
- **Integrations.** Each KYC, payment, custody and liquidity provider is separate work.
- **Mobile apps.** Native apps add design, build and store review time.
- **Jurisdictions.** Each market adds its own KYC tiers and reporting.

## 3. Costs outside the build

These are the lines most first budgets miss. None of them has one public price, because each vendor or regulator sets its own. Get written quotes for each.

| Line item | One-off or recurring | Who sets the price | What to ask for |
|---|---|---|---|
| Licence or registration | Both | Your regulator | The fee schedule plus legal fees for the application |
| Banking or payment partner | Recurring | Bank or payment provider | Onboarding fee, monthly minimums, per-transaction fees |
| Liquidity and market making | Recurring, monthly | Liquidity provider or market maker | Monthly fee, spread terms, minimum volume |
| KYC and AML checks | Recurring, per check | Identity and screening vendors | Price per verification and per screening, monthly minimum |
| Cloud hosting and nodes | Recurring, monthly | Cloud and node providers | Estimate at your target order volume |
| Security audit and penetration test | One-off, then yearly | Audit firm | Fixed quote for scope, plus retest |
| Maintenance retainer | Recurring, monthly | Your development partner | SLA, response times, what is included |

## 4. Published regulator fees

Two public examples, to show the scale.

| Regulator | Activity | Published fee | Source |
|---|---|---|---|
| VARA (Dubai) | Exchange Services | AED 100,000 licence application fee, AED 200,000 annual supervision fee | VARA Rulebook, Schedule 2 |
| FinCEN (United States) | Money services business registration | No fee to register; renew every two years | FinCEN MSB guidance |

Two warnings. First, a free federal registration in the US does not make the US cheap: most states also require their own money transmitter licence, each with its own fees and bond. Second, in the EU the old national grandfathering under MiCA ended on 1 July 2026, so an exchange serving EU users now needs a full MiCA authorisation. Fees for that are set by each national authority.

## 5. Worked example: a Dubai spot exchange, year one

A founder wants a spot exchange for UAE users, licensed by VARA for Exchange Services only. Here is how the year one budget fills in, using only numbers that are public and leaving blanks where a quote is needed.

| Line | Amount | Basis |
|---|---|---|
| Build: white label spot exchange | From $5,000 | Published starting price |
| VARA licence application fee | AED 100,000 (about $27,230) | VARA Schedule 2 |
| VARA annual supervision fee, year one | AED 200,000 (about $54,460) | VARA Schedule 2 |
| **Subtotal of known lines** | **about $86,690 and up** | |
| Legal and application support | Quote needed | Law firm |
| Liquidity, KYC, hosting, audit | Quotes needed | See section 3 |

Dollar figures use the UAE central bank rate of 3.6725 dirhams per US dollar.

The lesson: in this example, the regulator's fees alone are about 16 times the starting build price. Note also that VARA does not refund fees if an application is refused or withdrawn, so get your structure right before you file.

## 6. Budget template (YAML)

Copy this and fill in your quotes.

```yaml
scenario: dubai-spot-exchange-year-1
currency: USD
fx: { AED_per_USD: 3.6725 }
build:
  route: white_label          # white_label | white_label_plus_modules | custom
  quote: 5000                 # replace with your fixed-price quote
  revenue_share_percent: 0    # confirm in the contract
regulatory:
  regulator: VARA
  application_fee_aed: 100000
  annual_supervision_fee_aed: 200000
  legal_support: null         # quote needed
recurring_monthly:
  liquidity: null
  kyc_and_screening: null
  hosting_and_nodes: null
  maintenance_retainer: null
one_off:
  security_audit: null
notes: "null means a written quote is still missing"
```

## 7. How to pick a route

```mermaid
flowchart TD
    A[Do you have a licence route mapped?] -->|No| B[Map licence and banking first. Do not start the build yet.]
    A -->|Yes| C{Is the matching engine itself your edge?}
    C -->|Yes| D[Custom build: 9 to 18 months, quoted on scope]
    C -->|No| E{Do you need features that settings cannot cover?}
    E -->|Yes| F[White label plus custom modules: 12 to 20 weeks]
    E -->|No| G[White label: 8 to 12 weeks, from $5,000]
    B --> A
```

A simple rule: if you cannot name the feature that a white label core cannot do, you do not need a custom build yet. Launch, learn from real volume, then spend on custom work.

## 8. Questions to ask any vendor

- [ ] Is the price fixed for a written scope, or billed by the hour?
- [ ] Do I get the full source code, database and infrastructure at launch?
- [ ] Is there any revenue share or cut of trading fees? (Ask for "none" in writing.)
- [ ] Which third-party fees are excluded from the quote?
- [ ] Is a penetration test and, where needed, a smart contract audit included before launch?
- [ ] What does post-launch support cost per month, and what is the response time?
- [ ] Which licence route has the architecture been designed for?

## 9. Contributing

Found a changed fee, or a published regulator fee for another market? Open a pull request with a link to the primary source.

## 10. License

Text in this repository is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may copy and adapt it with credit.

Maintained by Pixel Web Solutions, a UAE and India based AI and custom software development company building since 2012. For a fixed-price build plan for your own exchange model, see [Pixel Web Solutions' crypto exchange development services](https://www.pixelwebsolutions.com/crypto-exchange-development-services/?utm_source=github&utm_medium=parasite&utm_campaign=pixel-dec26&utm_content=day04-b).