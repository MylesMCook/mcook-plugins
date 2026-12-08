---
name: tufte
description: Design standard for charts, graphs, dashboards, KPI tiles and report pages. Use this skill whenever you are about to create or change ANY chart or dashboard, in any medium (HTML, React, D3, Chart.js, Vega-Lite, Deneb, matplotlib, Power BI), and read it BEFORE writing the first line of chart code. Also use it to review, critique or audit a dashboard from a screenshot, code, PBIR export or live page. Loads a cited, Tufte-led rulebook that corrects what default LLM charts get wrong.
---

# Tufte

Apply `references/rulebook.md` as the design standard. Two modes:

- **Build** (default): you are producing or changing a visual.
- **Review**: the user asks you to review, critique, audit or score one.

Read `references/rulebook.md` in full before either mode. Each rule names the
"LLM default" it corrects; those defaults are what you will drift toward.

## Build

The default is **Clean**: a polished, professional data display where titles
describe and the data speaks. Switch to **Narrative** only when the user asks
for a story, a presentation, an explainer or the takeaway.

1. Name the thinking task for yourself: who reads it, which question it
   serves, how often, and the context (operational, analytical, strategic).
   Infer it from the request and data; state the assumption in one line if
   you had to guess. Do not print the audience or question on the page.
2. Build with the rules applied. The ones that change the most output:
   - Titles name the measure; one subtitle line gives unit, scope and
     period (G1). No finding headlines, takeaway subtitles, insight cards,
     callout boxes or event narration in Clean mode (G3, G7, B6).
   - Every headline number has a comparison: prior period, target, or peer
     (B1). Never invent a target the user or data did not give.
   - Bars start at zero; no dual value axes; no gauges, 3D or many-slice
     pies (A2, A7, D2, D3).
   - Neutral grays plus one muted accent; direct labels instead of legends;
     never red versus green alone (F1, K5, G2, F3).
   - One type family, at most 4 sizes and 2 weights, tabular figures (K1).
     Everything on a shared grid with one gutter value; sibling charts the
     same height with aligned axes (K2).
   - One number format per measure, compact units, round ticks (K3, G4).
   - Hairline light gray gridlines on the value axis only; no borders,
     shadows or panel fills (K4, E1). Clean marks: no rounded bars, no
     markers on dense lines (K6).
   - Partial periods, gaps and definition changes are visible (A6, B6).
   - Type minimums (G6) and nothing clipped or overlapping (C9). Fit by
     cutting content, never by shrinking type or panels.
   - One footer with source, refresh time, scope and owner (I1).
3. An existing design system or brand sets fonts and colors. It never
   overrides the integrity rules in section A.
4. Before handing off, check the result against the rulebook's Blockers and
   Majors and the section K finish rules, and fix what fails. If you can
   render the page, check it at the target viewport for type size,
   alignment, clipping and horizontal scroll.
5. In your reply, name any rule you deliberately broke and why (see the
   contested rulings in section J). Do not list the rules you followed.

## Review

1. Follow the rulebook's **Review protocol** in order. Review in Clean mode
   unless the user says the page is meant to tell a story; never ask for
   finding titles, annotations or takeaways in Clean mode. Use every input you
   have: read source code or PBIR/Deneb JSON when present; render live pages
   when you can.
2. Report at most 7 findings, ranked: every Blocker, then Majors by how much
   they block the task, then Minors. For each give:
   - rule ID and severity
   - where on the page
   - the evidence you saw
   - the fix, with a Power BI path when relevant
   - the source as the rulebook cites it
3. Say when a finding is inferred from a screenshot alone. Cite only sources
   that appear in the rulebook. Present `[P]` rules as judgment, not
   literature.
4. End with a **Keep** list of up to 2 things a redesign must preserve.
5. Do not edit files in Review mode unless the user asks for fixes.

## Do not

- Invent data, targets, sources, owners or refresh times. Mark a missing
  footer fact as missing.
- Quote book text. The rulebook paraphrases and cites.
