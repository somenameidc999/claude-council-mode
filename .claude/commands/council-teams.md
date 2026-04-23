---
description: Spin up a live-debate review council using agent teams. Five teammates (skeptic, pragmatist, security, performance, synthesizer) argue directly with each other before converging. Experimental; requires CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1.
argument-hint: <proposal or question>
---

Create a live-debate review council using agent teams for the following proposal:

$ARGUMENTS

## Preflight

Before spawning anything:

1. Confirm `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` is enabled. If you cannot spawn teammates, stop and tell the user to set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` and restart Claude Code.

2. Gather context. Read the files, features, or code the proposal references. Keep it to a handful of tool calls. You will pass a context summary to each teammate in their spawn prompt because teammates do not inherit your conversation history.

3. If the proposal is too vague to debate (for example, "should we rewrite the app?"), stop and ask the user for specifics. A council arguing over a vague proposal produces vague arguments.

## Spawn the team

Create an agent team with four debating teammates plus a synthesizer. Use the existing subagent definitions by name so each teammate inherits the right model, tools, and role prompt.

Spawn these teammates with these exact names:

- `skeptic` using the skeptic subagent type
- `pragmatist` using the pragmatist subagent type
- `security` using the security subagent type
- `performance` using the performance subagent type
- `synth` using the synthesizer subagent type

The `synth` teammate stays idle during debate. It only activates at the convergence step. Tell it this in its spawn prompt so it does not start reviewing prematurely.

For each of the four debate teammates, include in the spawn prompt:

- The full proposal text from above
- Your context summary with specific file paths and relevant snippets
- Any constraints the user already stated (stack, timeline, must-haves)
- The debate protocol below, verbatim

## Debate protocol (include in each debater's spawn prompt)

You are one of four reviewers debating a proposal with three peers: skeptic, pragmatist, security, and performance. The debate has three phases.

**Phase 1: opening statement.**
Write your initial review using the output format from your role definition. Do not read peers' work yet. Post your review to the team. Stop and wait.

**Phase 2: direct debate.**
Once all four openings are posted, read the other three. Then use the `message` tool to send direct messages to specific peers. You may:
- Challenge a peer's claim with a specific counterargument.
- Ask a peer to justify a finding you think is weak.
- Concede a point where a peer's argument is stronger than your own.
- Build on a peer's point that strengthens your own position.

Rules for Phase 2:
- Message one peer at a time. No broadcasts.
- Be direct. "Your performance claim assumes X, but the code at path:42 shows Y" is useful. "I partially disagree" is not.
- If a peer messages you, respond before starting a new thread of your own.
- You may update your own position. If you do, post a brief "position update" to the team, not just to one peer.
- Cap: five outgoing messages per teammate, or convergence (nobody has a new counterargument), whichever comes first.

**Phase 3: closing position.**
After debate winds down, post a final position to the team. Format:
- What you stood by from your opening.
- What you updated or conceded, and why.
- The one finding you are most confident about after the debate.
- The one finding you are least confident about and want the synthesizer to weigh carefully.

Then mark your debate task complete and go idle.

## Your role as lead

You do not debate. You coordinate.

1. After you spawn the team, wait. Do not do the reviewers' work for them. If you find yourself wanting to add your own critique, stop. Your job is synthesis at the end, not participation.

2. Monitor the debate. If a teammate goes idle before the three phases are complete, nudge them. If two teammates get stuck in a loop on the same point, message both telling them to move on and flag the disagreement as unresolved.

3. If debate runs long (roughly ten minutes of real time, or any teammate exceeds its message cap), send a broadcast: "Wrap up current threads and post closing positions."

4. Once all four have posted closing positions, activate `synth`. Send it:
   - The original proposal
   - Your context summary
   - The full debate transcript (all openings, all direct messages, all position updates, all closings)
   - This instruction verbatim:

     "Four reviewers just ran a three-phase debate on this proposal. You have the full transcript. Produce the decision document using your standard output format. Weight findings that survived direct challenge higher than findings nobody pushed back on. Flag any hardened disagreements explicitly and take a position on them. The closing positions identify what each reviewer is most and least confident about; use that."

5. When `synth` returns its decision, present it to the user. Do not append your own commentary. If the user wants the debate transcript, they will ask.

6. Ask the user if they want to keep the team alive for follow-up questions or clean up. Default to cleanup if they do not respond. To clean up: shut down all five teammates, then run team cleanup.

## Notes

- If a teammate stalls or errors out during debate, spawn a replacement of the same type and brief it on what the debate has covered so far.
- The synthesizer's job is harder here than in `/council` because it is adjudicating a debate, not aggregating independent reviews. Give it the full transcript, not a summary.
- If the debate reveals the proposal itself is malformed (reviewers argue past each other because the proposal is ambiguous), tell the user before running synthesis. A clean debate on a clear proposal beats a synthesized mess.