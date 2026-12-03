# flying-dutchman

**Autonomous PR integration crew.** Open a pull request, walk away, and let the ghost ship sail it to port.

Human code review is dead—we just replaced it with agents cosplaying as humans, posting polite bullet lists so another human can tell *their* agent to fix what the first agent already diagnosed. `flying-dutchman` kills the [meatproxy](https://meatproxy.me/) loop: instead of leaving PR comments for you to babysit, an autonomous crew of deterministic checks, sub-second Decision APIs, and stacked [ACP](https://agentclientprotocol.com/get-started/introduction) agents boards the PR, verifies claims against your handoff context, patches defects directly, proves the fix, and enqueues the merge.

## How the Ship Sails

Every pull request is treated as an **agent-to-agent handoff** (diff + `PLAN.md` + `.jsonl` session trace + authorship metadata) and routed through a strict cost-and-trust funnel—never spending frontier tokens on work a 20ms AST check or 300ms Decision model can settle:

1. **Hull Inspection (Zero-Token Deterministic Tier)**
   - **Anti-reward-hacking AST gates:** Runs Oxlint & deterministic verfication loops to block mocked units under test, fixed sleeps, flake masking, silent catches, prose comments, and un-justified type assertions (`// SAFETY:` claims are harvested for downstream audit).
   - **Formal specs & trace conformance:** Runs formal spec validation against subsystem specs and OpenTelemetry E2E traces (`conform`) to catch race conditions and state drift before any model wakes up.

2. **The Quartermaster (System One Decision Fabric)**
   - Evaluates batched `Choice`, `Score`, and `Noul` predicates in ~300ms (`TypeSafe Jev`, `OpenAI Decisions`, `Gemini Decision 1`).
   - Screens for prompt injection / malicious intent, scores multi-axis risk, checks [`dryrag`](https://www.npmjs.com/package/dryrag) for reinvented org capabilities, audits `// SAFETY:` and `PLAN.md` claims, gates 4-slot UI visual diffs, mines the author's `.jsonl` Chain-of-Thought for hidden doubt, and selects *only* the crew personas the diff actually warrants.

3. **The Boarding Crew (Headless ACP Specialists)**
   - Orchestrates isolated containers over `stdio` via `@agentclientprotocol/sdk`—using **Pi (`pi-acp`)** as the lean default worker and swapping in `codex-acp`, `claude-agent-acp`, `opencode acp`, or `cursor-agent acp` for true cross-provider, cross-harness adversarial review.
   - Hydrates context once on a neutral scout trunk and `session/fork`s across specialist roles (`Verify`, `Security`, `Scalability`, `Test Quality`, `One System`), cross-examining a read-only rehydrated Author session before overturning deliberate design choices.
   - Rehydrates encrypted per-PR sessions (`session/resume` / `session/load`) from CI cache so iterative fix rounds only process the latest `git diff` delta.

4. **Ship's Log ([`dryrag`](https://www.npmjs.com/package/dryrag) Compounding Memory)**
   - Agents don't repeat each other's detective work across PRs: *check → reuse, or build/revise → validate → contribute back*.
   - Compounds package skills, verified remediation playbooks, Playwright/visual-diff repro harnesses, and `tsmodel` specs—promoting writes only after verification passes.

5. **Safe Harbor & Mutiny (`HITL`)**
   - Crew containers run inside the project's `.devcontainer` with `main`-pinned harness configs, masked sentinel credentials (`mode: "mask"` via host proxy), and **zero push tokens**.
   - Candidate patches pass host-side symlink/path/secret verification and Tier-0/1 re-checks before **`cai-fixer`** commits atomically via GraphQL (`expectedHeadOid` CAS) and **`cai-gatekeeper`** enqueues the PR into Merge Queue once required CI checks turn green.
   - Humans are paged **only** for `Breaking` changes, `Out of Scope` drift, or `Unverified` circuit-breakers—never to fix a bug an agent already found.

## Quick Sketch

```js
import { sail } from 'flying-dutchman'

const voyage = await sail({
  pr: process.env.PR_NUMBER,
  baseRef: 'origin/main',
  defaultHarness: 'pi-acp',
  adversarialHarnesses: ['codex-acp', 'claude-agent-acp'],
  decisions: ['typesafe/jev-1.14', 'openai/gpt-6-luna-decisions', 'google/gemini-decision-1']
})

console.log(voyage.outcome) // 'enqueued' | 'hitl:breaking' | 'hitl:out-of-scope' | 'hitl:unverified'
```

## License

MIT
