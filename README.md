# PaisaKit

**13 free money calculators made for India.** SIP, EMI, old vs new tax regime, FIRE, PPF and more.
No sign-up, no ads, no tracking, and nothing you type leaves your browser.

🔗 **Live site:** https://paisakit.netlify.app

---

## What's inside

| Group | Tool | What it tells you |
|---|---|---|
| Grow money | **SIP** | What a monthly SIP grows into, with an optional yearly step-up |
| Grow money | **Lumpsum** | What a one-time investment becomes |
| Grow money | **Goal planner** | The monthly SIP you need for a goal, after inflation |
| Grow money | **PPF** | PPF maturity value and tax-free interest |
| Grow money | **FD** | FD maturity, plus what you keep after tax |
| Grow money | **CAGR** | How fast an investment really grew each year |
| Borrow | **EMI** | Monthly EMI, total interest, and the loan left each year |
| Tax | **Old vs new tax** | Which regime saves you more for FY 2026-27 |
| Plan | **FIRE** | Your FIRE number and the SIP needed to reach it |
| Plan | **Inflation** | What things will cost in the future |
| Plan | **50/30/20 budget** | Needs, wants and savings from your take-home pay |
| Plan | **Emergency fund** | How much to keep aside and how fast to build it |

Every tool updates live as you type, remembers your last inputs (in your own browser only), and explains how the number is worked out.

## Rates and rules used

- **Income tax:** FY 2026-27 (AY 2027-28) slabs for the old and new regimes. Includes the ₹75,000 / ₹50,000 standard deduction, the Section 87A rebate, 4% cess, and surcharge above ₹50 lakh. Assumes a salaried resident under 60. Surcharge marginal relief is not included.
- **PPF:** 7.1% a year (Oct–Dec 2026 quarter). The government reviews this rate every quarter.

If a rate changes, update the numbers in `index.html`. Look for the `NEW` and `OLD` slab arrays and the PPF tool's default rate.

## Run it locally

There's nothing to install. It's a single HTML file.

1. Download or clone this repo.
2. Double-click `index.html` to open it in your browser.

## Deploy your own copy

Drag the project folder onto [Netlify Drop](https://app.netlify.com/drop), or connect this repo to Netlify, Vercel or GitHub Pages. No build step is needed.

## Tech

- Plain HTML, CSS and JavaScript in one file. No framework, no backend.
- Font: [Schibsted Grotesk](https://fonts.google.com/specimen/Schibsted+Grotesk) from Google Fonts.
- Works on phones and supports light and dark mode.

## Disclaimer

PaisaKit is for learning and quick planning. **It is not financial, tax or investment advice.** Market-linked returns are never guaranteed. For big decisions, check with a SEBI-registered investment adviser or a chartered accountant.

## Contributing

Found a wrong number or want a new calculator? Open an issue or a pull request.


If PaisaKit helped you, give the repo a ⭐ and share it with a friend who still uses an Excel sheet for SIPs.
