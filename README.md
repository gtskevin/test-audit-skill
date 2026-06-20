<div align="center">

<img src="assets/banner.svg" alt="test-audit — AI writes the code, /test-audit checks it" width="800">

<br/>

[![GitHub Stars](https://img.shields.io/github/stars/gtskevin/test-audit-skill?style=for-the-badge&logo=github)](https://github.com/gtskevin/test-audit-skill/stargazer)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-7c3aed?style=for-the-badge)](#quick-start)
[![Codex](https://img.shields.io/badge/Codex-skill-4990e5?style=for-the-badge)](#quick-start)

**English** · [简体中文](README.zh-CN.md)

</div>

> [!NOTE]
> **Who is this for?** You build things by chatting with an AI agent. You never learned to code — let alone to test code. So when the AI says "done ✅", you have no way to know: did it quietly break something else? will it lose your users' data? `/test-audit` closes that gap: your AI examines its own changes, tests what matters, and tells you in plain language **what's safe, what's still risky, and what to do next**.

## The 30-Second Version

You install it once. Then, every time your AI finishes a feature, you type one command — `/test-audit` — and get back:

1. **One-line verdict** — safe to ship, ship with follow-ups, or bugs found
2. **What got checked** — in plain language ("the discount price recalculates correctly")
3. **What *didn't* get checked and why** — honestly stated, with who should check it
4. **Your single next step** — the one thing most worth doing before you call it done

> 📖 **Think of it as the building inspector.** The construction crew (your AI) says "all done." The inspector walks through with a checklist and hands you a report: these rooms passed, these weren't inspected, fix this one thing. You don't need to know plumbing to act on that report.

## Highlights

| | Feature | Why it matters |
|---|---------|---------------|
| 🧠 | **Zero testing knowledge required** | What to test, how, and how deep — it makes those calls so you don't have to |
| 📋 | **Plain-language report** | A verdict a non-programmer can act on — not a wall of jargon |
| 🛡️ | **Catches the AI's "fake done"** | AI checked half the workspace and said "no problems"? Cross-service change that local tests can't see? These false green lights get caught and labeled |
| 🔬 | **Doubles back on danger zones** | Changes touching login, payment, or user data get an adversarial second pass: "one bug is still hiding — find it" |
| 📚 | **Learns your project's pitfalls** | Every failure pattern that recurs gets memorized — the skill gets smarter about *your* kind of project over time |

## Quick Start

> ⏱️ One message to install. One command to run. No config, no test setup, no coding.

### Method 1: Tell Your AI (Recommended)

Just send this message to your AI tool:

| Platform | Copy this and send to your AI |
|----------|-------------------------------|
| **Claude Code** | `Install test-audit from https://github.com/gtskevin/test-audit-skill` |
| **OpenAI Codex** | `Install test-audit from https://github.com/gtskevin/test-audit-skill` |
| **Gemini CLI** | `Install test-audit from https://github.com/gtskevin/test-audit-skill` |
| **Cursor** | Download `skill.md` and reference it in `.cursor/rules/` |
| **Windsurf** | Download `skill.md` and reference it in `.windsurf/rules/` |
| **Other AI** | Paste the content of `skill.md` into your AI's custom instructions / rules directory |

> 💡 **Never used a terminal?** You don't need one. Open your AI tool, paste the command above — the AI installs it for you. From then on, whenever the AI finishes writing a feature, just type `/test-audit` and read the report.

### Method 2: Manual Install

<details>
<summary>Claude Code</summary>

```bash
mkdir -p ~/.claude/skills/test-audit
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/skill.md -o ~/.claude/skills/test-audit/skill.md
# optional — 9-scenario behavioral eval prompt suite
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/test-prompts.json -o ~/.claude/skills/test-audit/test-prompts.json
```
</details>

<details>
<summary>OpenAI Codex</summary>

```bash
mkdir -p ~/.codex/skills/test-audit
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/skill.md -o ~/.codex/skills/test-audit/skill.md
# optional — 9-scenario behavioral eval prompt suite
curl -sL https://raw.githubusercontent.com/gtskevin/test-audit-skill/main/test-prompts.json -o ~/.codex/skills/test-audit/test-prompts.json
```
</details>

## What You Get Back

After `/test-audit` runs, you get a compact report like this:

```
Verdict: ✅ Commit with follow-ups — 1 bug found, 1 assumption to confirm

Coverage map
  [behavior] Promo price recalculates when the payment dialog opens
             (tests/test_promo.py::test_refresh_on_dialog_open)
  [behavior] Locked price is NOT applied to already-paid projects
  [guard]    Payment callback URL constant unchanged (source-level
             assertion — no behavioral fixture exists for the callback path)

Not covered here + why
  • Real payment round-trip            → owned by test-env payment smoke
  • nginx timeout chain (180s → 300s)  → owned by scripts/prod-config-check.sh

Next verification step
  Run scripts/release-smoke-test.sh on the test env before deploy.

Assumptions to confirm
  1. Assumes the entry gate checks the pre-discount amount
  2. Assumes status "05" means reject, not success (per incident doc)

Bug found
  api/promo.py:88 — price lock reads a stale cache after re-login.
```

Reading it takes 30 seconds: the first line tells you if you're safe; the middle tells you what's proven; the bottom tells you the one thing to do next — and the "assumptions" section lists the business rules it had to guess about, phrased as questions you can answer *even without reading code* ("should the gate check the price before or after discount?").

## How It Works

One pass, six steps, zero questions asked back to you:

```
① Find what changed → ② Learn your project's test setup → ③ See what's already tested
→ ④ Write the missing tests → ⑤ Run them (and hunt for bugs) → ⑥ Report in plain language
```

A few behaviors worth knowing about:

- **It reuses your project's setup.** Whatever test framework your AI already set up (pytest, Jest, …) gets used. It never installs new tools, and if the test setup itself is broken, it says so instead of pretending.
- **It checks the whole workspace, not just the obvious folder.** Many projects are several git repos side by side; a skill that only checks the first one gives you a false "all clear." This one doesn't.
- **It doesn't trust itself on dangerous changes.** Anything touching login, payment, permissions, or deleting data gets extra scrutiny — including a second, independent review that hasn't seen the author's reasoning.
- **It flags what it *can't* verify.** Things like "two servers talking to each other" can't be proven by local tests — instead of hiding that, the report names it and tells you which of your existing scripts or checks owns it.

<details>
<summary><b>Under the hood (for the technically curious)</b></summary>

**Risk-based depth:**

| Risk | Examples | Depth |
|------|----------|-------|
| **High** | Auth, permissions, data isolation, payment, destructive ops | Every branch + edge cases + error paths |
| **Medium** | API endpoints, DB operations, user-facing logic | Happy path + 1-2 edge cases + error path |
| **Low** | Helpers, formatters, internal utilities | Happy path + 1 boundary case |

**Expected values need provenance.** For contract semantics (status-code meanings, cross-service fields, payment outcomes), assertions must cite an external source — API docs, design docs, incident write-ups — not what the implementation currently returns. This is what breaks the "test author legalizes the code author's bug" loop.

**[behavior] vs [guard]:** `[behavior]` = the code really executed and its output was asserted. `[guard]` = a source-level assertion that a pattern still exists — weaker (it can miss a new caller that breaks the contract), so it's always labeled. You never over-trust a guard as a real test.

**Independent auditor:** for high-risk changes, a fresh subagent audits the diff *de-authored* — it receives only the diff, file paths, and contract docs, not the original session's reasoning. Where its conclusions differ, that difference is signal.

**Falsification pass:** green tests on high-risk changes trigger an adversarial re-read across four risk classes — timing/ordering, contract semantics, data/edge values, config/environment.

The full decision framework (test-type selection matrix, retry discipline, pitfall table) lives in [`skill.md`](skill.md).
</details>

## Why This vs Alternatives

| Alternative | What it does | What test-audit adds |
|-------------|--------------|---------------------|
| Asking your agent "add tests" | Writes *some* tests, asks *you* which framework and how deep, reports "done ✅" | Makes those decisions itself — and reports what is **not** covered, not just what is |
| Coverage tools (`pytest-cov`, `istanbul`) | Measure which lines were *executed* | Executed ≠ actually verified. test-audit targets what matters by risk and labels how strong each check is |
| Hiring a tester / asking a friend | The best judgment available | Scarce, slow, usually skipped. test-audit is the always-available first pass — and it lists its assumptions so a human only reviews what matters |

**Honest limits** (stated in every report, not just here): it only proves what repo-local tests can prove — cross-server flows, real payment providers, and browser rendering are listed as *not covered* with the owner named. It finds and reports bugs but can't stop a bad deploy by itself. "Ready to commit" ≠ "ready to deploy" — the report always points you at the next check.

## FAQ

<details>
<summary>I can't code at all. Can I really use this?</summary>

Yes — that's exactly who it's built for. Installing is one message to your AI; running is one command (`/test-audit`); the report is written to be acted on, not parsed. The only "technical" thing you'll do is read a one-line verdict and decide whether to continue or ask your AI to fix what was found.
</details>

<details>
<summary>Will it touch my project's code?</summary>

No. It reads your changes and adds new test files; your business code stays untouched. If it finds a bug, it *reports* it with a suggested fix — it never rewrites your code on its own.
</details>

<details>
<summary>Does it cost extra money?</summary>

No separate service or subscription. It runs inside the AI agent you already use (Claude Code, Codex, …), so it consumes your existing plan's usage like any other task the agent performs.
</details>

<details>
<summary>Do I need an existing test suite?</summary>

No. If your project already has tests, it reuses them and follows their patterns. If not, it sets up a minimal, verified foundation first. Either way it confirms the test setup actually runs before writing a single test — a "pass" on broken infrastructure is worse than no test at all.
</details>

<details>
<summary>My project uses Python / JavaScript / … — does it work?</summary>

Framework-agnostic by design: it reads your project to discover the framework (pytest, Jest, Vitest, …) and adopts it. Test type follows code nature — unit tests for pure logic, integration tests for APIs and databases, interaction tests for UI logic.
</details>

<details>
<summary>What if it finds a bug in my code?</summary>

It records the bug, keeps checking the rest, and lists every bug (location, issue, suggestion) at the end. It also scans for sibling occurrences of the same bug class — one discovery, batch investigation. Then you hand the list to your AI to fix.
</details>

<details>
<summary>Can it run E2E or browser tests?</summary>

No — by design. Repo-local tests can't prove cross-server or in-browser flows. Instead of faking confidence, every such item lands in the report's "not covered here" layer with the named owner (your smoke script, E2E suite, or a manual check on your test server).
</details>

<details>
<summary>How does it get smarter over time?</summary>

A built-in flywheel: when a run hits the same *new* failure pattern twice, the skill appends it to its pitfall table (route-ordering traps, schema mismatches, …) — the judgment encoded in the skill grows from real usage.
</details>

## Contributing

The highest-value contribution is not code — it's a **real failure pattern**. If `/test-audit` hit the same new pitfall twice in your project, that pattern belongs in the skill's pitfall table. See [CONTRIBUTING.md](CONTRIBUTING.md).

<details>
<summary>Evolution</summary>

- **v2.2.1** (2026-08-15) — token diet: skip the redundant independent-audit dispatch when invoked from a deploy gate; zero behavior change otherwise
- **v2.2** (2026-08-15) — expert-gap closure: falsification pass on high-risk changes, assumptions-to-confirm layer, verification-asset inventory, independent de-authored auditor
- **v2.1** (2026-08-15) — coverage honesty: multi-repo false-green guard, cross-service boundary detection, expected-value provenance discipline, 4-layer report
- **v2.0** — autonomous test expert with failure-mode encoding

Full changelog: [CHANGELOG.md](CHANGELOG.md) · maintainer docs: [MAINTAINING.md](MAINTAINING.md)
</details>

---

Built by a vibe coder, for vibe coders — every rule in [`skill.md`](skill.md) traces back to a failure that actually happened in a real shipping product. If `/test-audit` saves you one broken release, a ⭐ helps other non-technical builders find it.

[English](README.md) · [简体中文](README.zh-CN.md)
