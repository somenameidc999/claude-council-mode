---
description: Run the five-agent review council on a proposal, plan, or architecture decision. Dispatches skeptic, pragmatist, security, and performance in parallel, then synthesizes.
argument-hint: <proposal or question>
---

Run the review council on the following proposal:

$ARGUMENTS

## Instructions

1. First, gather context. If the proposal references specific files, code, or features, read them now so you can pass concrete context to each reviewer. Spend no more than a few tool calls on this step.

2. Dispatch the following four subagents in parallel using the Agent tool. Send each reviewer:
   - The exact proposal from above
   - A brief summary of the context you gathered (file paths, relevant snippets)
   - Any constraints the user already stated (stack, timeline, must-haves)

   The four reviewers:
   - `skeptic` for hidden assumptions and failure modes
   - `pragmatist` for cheapest viable path and scope cuts
   - `security` for threat model, data, auth, secrets
   - `performance` for complexity, scaling, cost

3. Wait for all four reviewers to return.

4. Then invoke the `synthesizer` subagent. Pass it the four reviewer outputs verbatim. The synthesizer produces the final decision document.

5. Return only the synthesizer's output to the user. Do not restate the four individual reviews unless the user asks for them.

## Notes

- The reviewers are independent. Do not pre-filter their findings.
- If a reviewer's output is clearly off-topic (for example, security review on a pure refactor with no auth surface), note it briefly in a pre-amble and proceed.
- If the proposal is too vague to review, stop and ask the user for specifics before dispatching.