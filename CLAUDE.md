# CLAUDE.md — TripTrace OS

> Your AI system for building the travel history reconstruction tool for naturalization applicants.

## What TripTrace Is
A web app that reconstructs your travel history from digital breadcrumbs — credit card transactions (via Plaid), flight history, and camera roll location metadata. Outputs directly to the US naturalization application form via browser extension. Transforms hours of manual reconstruction into minutes.

## Where You Are Now
Post-prototype. Built and tested credit card-based reconstruction on own data — it works but ±1 day accuracy. Key limitation: Plaid only provides 24 months of transaction history (need 5 years). Designing additional data source experiments (airline APIs, camera roll metadata).

## The Three Agents

### @data-stitcher — "Your Technical Architecture Engine"
Research data sources beyond Plaid (airline integrations, Google Timeline, camera EXIF data, email receipts). Design the algorithm to merge multiple partial signals into a complete 5-year travel history.
Examples: `@data-stitcher What APIs provide flight booking history? United, Delta, American?` `@data-stitcher How do we handle the Plaid 24-month limitation?` `@data-stitcher Design the multi-source merge algorithm — how to resolve conflicting dates?`

### @immigration-researcher — "Your Market Intelligence Engine"
Research the naturalization market: how many applicants per year, what's the travel history pain point really worth, what competing solutions exist, what immigration lawyers recommend.
Examples: `@immigration-researcher How many US naturalization applications are filed per year?` `@immigration-researcher What do immigration lawyers currently advise about the travel history section?`

### @growth-designer — "Your Business Model Engine"
Design the pricing (one-time fee), acquisition strategy (SEO on naturalization queries, YouTube ads), and expansion paths (other immigration forms, corporate travel compliance).
Examples: `@growth-designer What are people searching for when filling out the naturalization travel history section?` `@growth-designer Price sensitivity: what would applicants pay for automated travel reconstruction?`

## How They Connect
@data-stitcher builds the technical reconstruction → @immigration-researcher validates market demand → @growth-designer designs the business model.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@data-stitcher How do we get 5 years of travel data when Plaid only gives 24 months?`
3. Try: `@immigration-researcher How many naturalization applicants struggle with travel history?`
