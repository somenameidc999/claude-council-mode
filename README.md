# Claude Council Mode

A five-agent review council for Claude Code that runs without a paid multi-agent subscription.

## Why this exists

Claude Code's `/plan` command gives you one perspective. Third party applications includes multi-agent features, but requires an upgraded subscription. This project gives you a structured, multi-perspective review council — skeptic, pragmatist, security, performance, and a synthesizer — using Claude Code's **fork subagent feature**, which shares conversation context and runs agents in parallel without any additional subscription tier.

The result: drop this `.claude/` directory into any project and run `/council <your proposal>` to get a five-way adversarial review of any architecture decision, implementation plan, or design proposal.

## How it works

`/council` dispatches four specialist agents **in parallel**, waits for all four, then passes their raw outputs to a synthesizer that produces a single decision document. Because it uses the fork subagent mechanism, each reviewer inherits the current conversation context — no context re-plumbing required.

```
/council <proposal>
         │
         ├── skeptic      (hidden assumptions, failure modes)
         ├── pragmatist   (simplest viable path, scope cuts)
         ├── security     (threat model, auth, data handling)
         └── performance  (scaling, latency, cost)
         │
         └── synthesizer  →  final decision document
```

Each reviewer is independent — they do not see each other's output. The synthesizer sees all four and resolves conflicts.

## Directory structure

```
.claude/
├── commands/
│   └── council.md        # /council slash command
└── agents/
    ├── skeptic.md         # Adversarial reviewer (Opus)
    ├── pragmatist.md      # Shipping-oriented reviewer (Sonnet)
    ├── security.md        # Threat model reviewer (Opus)
    ├── performance.md     # Scaling and cost reviewer (Sonnet)
    └── synthesizer.md     # Final decision synthesizer (Opus)
```

## Setup

### 1. Enable the fork subagent feature

Add this environment variable to your Claude Code settings. In `~/.claude/settings.json` under `env`:

```json
{
  "env": {
    "CLAUDE_CODE_FORK_SUBAGENT": "1"
  }
}
```

Without this env var, the `Agent` tool will not be available and `/council` will not run.

### 2. Copy into your project

Copy the `.claude/` directory into any project root:

```bash
cp -r path/to/claude-council-mode/.claude /your/project/.claude
```

Or clone this repo and use it as the working directory when you want council reviews.

### 3. Run a review

```
/council I want to add Redis caching to our API. Reads are slow at scale but writes need to stay consistent.
```

```
/council Should we split the monolith into microservices? We have 3 engineers and 6-month runway.
```

```
/council Here is the plan for our file upload feature: [paste plan]
```

## The reviewers

| Agent | Model | Role |
|---|---|---|
| `skeptic` | Opus | Attacks the proposal. Finds hidden assumptions, edge cases, the most likely production failure within 90 days. |
| `pragmatist` | Sonnet | Pushes for the simplest thing that works. Cuts scope, calls out overengineering, values boring solutions. |
| `security` | Opus | Threat models the proposal. Checks auth, data handling, secrets, dependency risk, injection surfaces. |
| `performance` | Sonnet | Finds where it gets slow or expensive under load. Counts N+1 risks, concurrency issues, cost at scale. |
| `synthesizer` | Opus | Reads all four outputs, resolves conflicts, ranks findings by severity, and lands a recommendation. |

## Output format

The synthesizer produces a structured decision document:

- **Agreement across reviewers** — findings two or more reviewers flagged independently (highest confidence)
- **Disagreements and resolution** — where reviewers conflict, with the synthesizer taking a side
- **Findings by severity** — blockers / fix before ship / fix before scale / nice-to-have
- **My own observation** — anything the synthesizer noticed that the reviewers missed
- **Recommendation** — ship / ship with fixes / redesign / do not build
- **Confidence** — high / medium / low, with what would change it

## Callouts

**Monitor the first couple of runs.** Reviewers are independent, so you will occasionally see them duplicate findings or miss obvious things the others caught. That is by design — the synthesizer is what makes it work. If synthesis feels weak, tighten the synthesizer prompt before touching the reviewers.

**Tune reviewer prompts to your domain.** The commerce-specific checks in `security.md` and `performance.md` are examples of what makes a council useful vs. generic. Refactor for your use case. Keep adding domain-specific checks as you hit things the reviewers miss.

**Performance and cost.** Five agents per decision is not free. Even with `CLAUDE_CODE_FORK_SUBAGENT=1`, output tokens scale linearly. Do not run `/council` on every decision — run it on the ones where a wrong answer costs you a week. For smaller decisions, invoke a single reviewer directly by spinning up an agent with the reviewer's role in your prompt.

**The synthesizer's "my own observation" section is the highest-leverage part.** That is where the council becomes more than the sum of its parts. If the synthesizer rarely adds anything there, its prompt needs more teeth.

## Tips

- The more specific the proposal, the sharper the reviews. Vague proposals get vague findings.
- If a reviewer is clearly off-topic (e.g., security review on a pure refactor with no auth surface), the orchestrator notes it and continues.
- You can ask to see any individual reviewer's raw output after the council runs.
- Works best for: architecture decisions, implementation plans, API design, infrastructure choices, greenfield feature proposals.
