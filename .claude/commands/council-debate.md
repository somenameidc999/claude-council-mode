---
description: Run the review council with rebuttal rounds. Each reviewer sees peers' initial takes and writes counterarguments before synthesis. Use for high-uncertainty decisions.
argument-hint: <proposal or question>
---

Run the review council with rebuttal rounds on the following proposal:

$ARGUMENTS

## Instructions

1. Gather context. Read any files or features the proposal references. A few tool calls maximum.

2. **Round 1: independent takes.**
   Dispatch skeptic, pragmatist, security, and performance in parallel. Send each the proposal and your context summary. Wait for all four.

3. **Round 2: rebuttals.**
   Dispatch the same four reviewers again in parallel. Send each:
   - The original proposal
   - Its own round-1 output
   - The round-1 outputs of the other three reviewers
   - This instruction verbatim:

     "You just gave a round-1 review. Here are the round-1 reviews from your three peers on the same proposal. Write a rebuttal. For each peer: what do you disagree with and why, what did they miss from your lens, where are they right and you need to update your own view. Do not restate your round-1 review. Do not hedge. If a peer's point is stronger than yours on a particular finding, say so explicitly. Keep it under 400 words."

   Wait for all four rebuttals.

4. **Synthesis.**
   Invoke the synthesizer. Pass it all eight outputs (four round-1 reviews, four rebuttals) verbatim. Add this instruction:

   "Pay particular attention to where reviewers updated their views in round 2, and where disagreements hardened. The hardened disagreements are what you must resolve."

5. Return only the synthesizer's decision document.

## Notes

- If round 1 shows strong agreement across all four reviewers, skip round 2 and go straight to synthesis. Tell the user you did this.
- If any reviewer's round-2 output just restates round-1 without engaging with peers, flag it. Usually means the proposal lacks enough detail for rebuttal to add value.