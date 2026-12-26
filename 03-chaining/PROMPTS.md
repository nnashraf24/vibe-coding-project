# PROMPTS.md: Living Prompt Pack

> Module 3 · Prompt Chaining. Re-architect the build with prompt chains; capture the reusable ones here.

## How to use this pack

_Each prompt is a reusable step. Chain them: the output of one becomes the input to the next._

## Prompt chain: Prompt Chaining for Dashboard 

### Step 1: Expand: add the two missing screens
```
Build the next phase of this app in a strict sequence:
1. Add a screen "Metric Detail View".
2. Add a screen "Action/Decision Insight".
3. Navigation: write the logic so Metric Detail View links to Action/Decision Insight.

Build these in order so Metric Detail View is the anchor for Action/Decision Insight.
```

### Step 2: Behavior: handle loading, empty and error states
```
Apply the following logic constraints to the Dashboard (With interpretation & Today) flow:
- Use skeleton screens for the Key Metric Cards and Status Summary Counts loading state.
- If no data is present, show the empty state: "No activity yet. Start tracking events in your product to see your metrics, targets, and likely causes here.".
- On fetch failure, trigger the error state: "Connection lost. Please refresh the dashboard and reload your latest metrics.".

Maintain the same design language throughout and tether all behavior strictly to these rules.
```

### Step 3: Refine: polish one thing on one screen
```
The The Dashboard (With interpretation) needs a professional Stripe-style polish.
1. Start by listing the 3 biggest gaps in typography and spacing compared to the Stripe Dashboard design system.
2. Once you've identified those, resize the headers and update the metric card typography, spacing, and status pill hierarchy to match.

Don't change anything else in the project or touch the underlying logic.
```

## Reusable techniques learned

- _____
- _____

## What broke (and the fix)

_Where a single mega-prompt failed and chaining fixed it._

_____

## Show & Swap read

_What my partner understood from my prompts with no explanation, and what I'll change._

- **What they said each prompt does:** NA - Saved for Part 2 of Lab 
- **What they'd swap to reuse it:** NA - Saved for Part 2 of Lab 
- **What I'll tighten:** NA - Saved for Part 2 of Lab 
