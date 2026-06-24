# F8 — How it works

**Status:** Proposed · **Depends on:** none

## What the mockup shows

A standalone page: 4-step donor journey (choose orphan + plan → allocated within
a week → procured/delivered in 4–6 weeks → photos + updates), plus a "where the
money goes" breakdown bar (92% to child / 5% ops / 3% processing) sourced from
audited figures.

## Current state

Only a compressed 3-step version exists, embedded in the home page hero
(`src/components/home/HowItWorks/HowItWorksSection.tsx`) — no standalone page,
no money-breakdown visualization, no 4th step ("get updates") as a distinct
beat.

## Gap

A new standalone page (`/how-it-works`) expanding the existing 3 steps to 4 and
adding the money-flow bar. The step copy is largely static/marketing content,
not data-driven — the only live data is the money-breakdown percentages.

## Backend design

- The 92/5/3 split is the same audited-figures data F9 (Transparency) needs in
  full detail — see F9's backend design rather than building a separate
  endpoint here. This page can either fetch the same summary endpoint F9 uses
  (just rendering 3 numbers instead of F9's full breakdown) or hardcode the
  split if it's only updated annually alongside the audit — a low-stakes choice,
  defer to F9's design.

## Open questions

1. Is the money-breakdown percentage update-frequency truly annual (tied to the
   audit cycle), making a hardcoded constant acceptable, or does it need to be
   live-computed per F9? Decide once for both frames.
