# GramUdyam

**A guided business and loan planner for rural entrepreneurs.**
Enter your village, a business idea and how much money you can put in. GramUdyam suggests a loan scheme, works out the repayment schedule and gives a simple viability check.

**Live demo:** https://omr487.github.io/Hackathon/gramudyam4.html
*(Open in Chrome or Safari. The voice input needs the https link above.)*

---

## Problem

First-time rural borrowers often don't know which scheme they qualify for, what their EMI will be, or whether the business can actually repay the loan. Bank forms and jargon make it harder.

## What it does

- **Quick prompt:** type or speak something like `Rampur village Barabanki, 100000 margin, dairy` and the form fills itself.
- **Scheme matching:** 10% margin + 90% loan structure.
  - Micro Finance for projects under ₹1.40 lakh (max ₹1.25 lakh at 6.5%, 3 years, 3-month moratorium).
  - Term Loan above that (8%, 7 years, 6-month moratorium, max ₹45 lakh).
- **Repayment schedule:** quarterly EMI, principal and interest split, moratorium handling, with CSV export.
- **Viability check:** estimates monthly profit and debt coverage (DSCR) from the capital deployed. Plans can come out as *Workable*, *Risky* or *Not viable*.
- **Local view:** reach, competition and pricing summary, plus a SWOT for the business.
- **Guided advisor:** answers common questions about documents, risks, moratorium cashflow and scheme comparison.
- **Voice input and language switch:** English, Hindi, Marathi, Tamil, Bengali (labels and headings; the full report is currently English).
- **Mobile friendly and printable report.**

Sectors covered: dairy, retail, textiles and tailoring, agro processing, poultry, handicrafts, CSC and digital services.

## How it works

A single self-contained `index.html` (HTML, CSS and vanilla JavaScript), with no backend and no API keys.

- Loan and EMI numbers use standard amortisation formulas.
- The advisor and quick prompt use keyword and pattern matching. It is a rule-based guide, not a generative AI model.
- Voice input uses the browser's Web Speech API.

## Important limitations

- Business revenue, cost and capacity figures, and the household, competitor and price numbers, are **illustrative assumptions per sector**, not surveyed village or district data. The viability score is a planning aid, not a lending decision.
- Scheme terms are taken from the problem statement and should be verified against official sources before real use.
- Translation covers headings and controls only.
- Voice input depends on the browser and needs https and mic permission.

## Run locally

Open the HTML file in a browser. For voice input, serve it over https (for example with GitHub Pages).

## Roadmap

- Replace placeholder assumptions with real district and market data.
- Recommend the loan size that actually works for a given business.
- Full translation of the report and advisor.
- Optional LLM-backed advisor.

## Tech

HTML5, CSS3, JavaScript, Web Speech API. Tested with TestSprite and manual checks on desktop and mobile.

## Team
- @Omr487
- @aryan04082007
- @dhruvrana157
- @Ronit1906
- @KabirVyas_01
