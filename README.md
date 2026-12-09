![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Septic Verdict

**Live:** https://thebullbrew.github.io/septic-verdict/
**Repo:** https://github.com/thebullbrew/septic-verdict

An old septic system is not a mystery. It is a bill with a date you do not get to pick.

## What it does

Prices the three roads for an aging septic system over your actual holding period:

- **Nurse it** — pumping and maintenance, plus the expected cost of a mid-hold failure priced as an emergency replacement at 115% of quote.
- **Repair, then replace** — a repair quote that buys a stated number of years, then replacement at today's quote, with failure risk running in between.
- **Replace now** — planned replacement on your schedule, with a young system's low residual risk.
- **Connect to sewer** (when available) — tap fee + trenching + tank decommissioning + an escalating monthly bill that never stops.

It returns a wax-seal verdict — CONNECT / REPLACE NOW / REPAIR & HOLD / NURSE IT / CLOSE CALL / VERIFY FIRST (which fires when an old, risky system has never actually been inspected) — plus a full expected-cost ledger, a break-even monthly sewer-bill solver, the chance the system fails during your hold, and a sensitivity table showing how fast nursing it gets expensive if the failure odds are worse than modelled. Four presets, saveable cases, copy summary. Everything runs locally in your browser.

## The method

Annual failure chance starts at 1.5% for a young system and climbs 0.6 points per year past age 12, plus 3 points when the house is overloaded (more than two people per bedroom) and 2 points when pumping is five-plus years overdue, capped at 25%. Chance of at least one failure over the hold is compounded honestly — 1 − (1 − p)^years — and a failure is priced at emergency rates, because failures never arrive on a convenient Tuesday with three quotes in hand. Sewer running costs escalate yearly; a monthly bill you can read beats a buried bill you cannot.

## How to run

Open `docs/index.html` in any browser, or visit the live link above. No build step, no backend, no accounts. Works offline as a PWA after the first visit.

*Daily finance & real-estate tools by The Bull Brew — bold but polite, plain-spoken investor math.*
