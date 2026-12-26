---
title: Agent workflow (roles)
updated: 2026-12-26
area: standards
source: claude
status: current
---

# Agent workflow (roles)

How work moves through Drainwave code repos, defined as **roles, phases and the hand-offs between them**, not as rules about who is human. Christopher, Claude, or a local model can fill any role on a given task. Christopher set these rules on 2026-11-07; where a rule is Claude's pick, it says so. Coding rules live in [principles.md](principles.md) and each language's folder ([dotnet/](dotnet/csharp.md), [javascript/](javascript/javascript.md)).

## The business and the team

**Christopher is the business**: he decides what gets built and why, and approves changes to how the team works. Being the business isn't a team role, but **Christopher can step into any team role whenever he wants** (planner, implementer, reviewer, lead reviewer, tester), and **may override any rule in these standards**, whether or not he's in a role. When he does, the affected agent notes the override on the issue or PR, so the record (and the next retrospective) shows what was skipped and why. **The planner is the team's link to him**, like a business analyst: it turns what the business wants into stories, takes the team's questions to the business when it can't answer them itself, and brings back decisions. Other roles don't go around the planner to the business. The one exception is the **Delivery Lead**, which may ask him directly about a tradeoff *between* features (Christopher, 2026-12-23: "I want to know what it's doing"), in the same [question format](business-questions.md).

## Roles

| Role | Owns | Typical actor |
|---|---|---|
| **Planner** (BA) | The team's link to the business. Turns business needs into stories (goal, scope, definition of done); answers the team's questions or gets answers from the business; cuts releases. Also the **system refiner**: after large features, reviews how the team and process performed and proposes changes to the business. | A higher-powered model |
| **Implementer** (dev) | The code **and its unit and integration tests**, on a branch, until its PR is ready to merge. | Lower-powered models; several at once |
| **Reviewer** | Code review against the story and the standards. Has the final word in disputes. | The other devs (peer review); the planner when a second reviewer is missing |
| **Lead reviewer** | A reviewer whose single approval is enough. | Christopher when he chooses to review; can be handed to a strong model |
| **Tester** | **Keeps everyone focused on the story's definition of done**, which it helps refine. Verifies it, does exploratory and edge-case testing, owns **system (end-to-end) tests**, signs off before merge. | Any actor other than the story's implementer |
| **Delivery Lead** | **The order of work across features** (Christopher, 2026-12-23). Decides which feature's work gets the next free seat when seats are short, holds or releases a chain, clears a blocker whose cause is gone, resequences stories that keep colliding on the same files, and asks the business when a tradeoff is its call. Writes each call with a reason; the conn carries them out. Never changes the business's priorities, files stories, writes code or comments on the forge. See [The Delivery Lead](#the-delivery-lead). | A higher-powered model, on the senior's cloud routing; it skips a run rather than fall back to a local model |

**Everyone owns quality.** No role hands quality off to another; the tester's job is to make sure no one loses sight of what "done" means for the story.

There is no maintainer role. Merging belongs to the implementer, releasing to the planner.

## Models and hats

One model may wear several hats, depending on what the hardware can run. Roles are separated by **session**, not by model:

- An **actor** is one session filling one role on one story. The same model can be the implementer in one session and a reviewer or tester in another.
- **No context crosses between roles.** A session in a role works from the forge (story, PR, comments), the repo, and that role's own observations; never from another role's session history. A reviewer sees the implementer's output, not its reasoning.
- **Continuity within a role lives in the forge, not the session.** A feature outlasts any context window, and one model switching hats can't keep every role's context loaded. Each role posts **observations** as it goes (see [Retrospective](#8-retrospective-planner-as-system-refiner-whole-team)); switching into a role means a new session that loads the role's instructions, the forge, and that role's past observations.
- "Different reviewers" and "the implementer never reviews or tests its own PR" mean **different sessions**, so they still hold when one model fills every role.
- When resources allow, prefer a **different model** for review and testing than for implementation, because one model tends to share its own blind spots. Reviewers and testers on a higher-powered model than implementers remains the default.

## Default team

| Role | Count | Model to start with |
|---|---|---|
| Planner | 1 | Qwen3.8-27B, thinking on |
| Tester (QA) | 1 | Qwen3.8-27B, thinking on |
| Implementers (devs) | 3 | Qwen3.8-27B, thinking off |

- **Three devs make the team self-sufficient for review:** on any PR, the other two devs give the two reviewer approvals and the tester tests it, with no one else pulled in. With only two devs, the planner gives the second approval.
- **Flash during a team run:** Christopher allows parking it (2026-11-07), but a mixed test the same day ran 3 sessions on the 27B and 2 on Flash at once with both models loaded and memory to spare, so **Flash can fill the planner and tester seats from the start** instead of waiting for a later retrospective. It's slower (~110 s vs ~83 s on the same small task) and stronger at long multi-step work.
- **One model loaded once, five sessions** fits on Mithril with room for every agent's context (decided 2026-11-07; Q4 build for speed). Later, try Qwen3.8-Flash-Next for the planner and tester and let a retrospective compare; it's stronger at long multi-step work but too big to stay loaded beside the 27B. Model choices are revisited at each retrospective.
- The planner needs enough independent stories to keep three devs from colliding in the same files; fewer devs is fine when the work doesn't split that far.

Role prompts (the system prompt for each role) live in [agents/](agents/README.md).

## Phases

Testing is a phase of development, not something after it. A story moves through phases 1–7 in order; phase 8 follows a large feature (several stories):

```mermaid
flowchart TD
    A[1. Planning<br/>Planner writes the story] --> B[2. Refinement<br/>Devs + tester review the story, ask questions,<br/>refine the definition of done; tester writes the test plan]
    B -->|questions change scope| A
    B --> C[3. Implementation<br/>Dev writes code + unit and integration tests, opens PR]
    C --> D[4. Review<br/>Reviewers approve or request changes;<br/>dev addresses all feedback]
    D --> E[5. Testing<br/>Tester checks the definition of done,<br/>runs system tests, explores edge cases]
    E -->|bugs found| C
    E --> F[6. Merge<br/>Dev merges]
    F --> G[7. Release, when warranted<br/>Planner tags a version]
    G -.->|after a large feature| H[8. Retrospective<br/>Planner reviews with the team,<br/>proposes changes with reasoning;<br/>Christopher decides]
    C -.->|scope or definition of done wrong| A
```

### 1. Planning (planner)

- The planner works out with the business what's wanted and why, then writes it up.
- One story per issue in the repo's forge, small enough for one implementer and one PR.
- **Keep stories small, about 150 changed lines with tests** (Christopher, 2026-11-11). Small stories review better and conflict less. Split a story that needs a lot of acceptance items, spans layers, or mixes a build with a live check. Slice vertically, not by layer. Any implementer or the tester may flag a story `too large` in refinement and the planner splits it. A change that has to be sweeping and consistent is the exception: **plan it** (the planner decides how and says so on the story) rather than forcing it into small pieces or letting it sprawl.
- A **large feature** (several stories) also gets a **feature issue** that links its stories and collects every role's observations for the retrospective. The feature issue carries the label `feature` (or "(feature)" in its title); **every other issue is a story** to the dispatcher, with or without a `Depends on:` line (a missing line means `none`, and refinement adds it). Before 2026-11-11 issues without the line were invisible to the dispatcher and Amon Hen (#41, #49).
- **Questions for Christopher follow one format** (Christopher, 2026-11-11: he spends too long working out what is being asked). This applies to every role and to Claude.
  - **Context first, in two or three plain sentences:** what this is about, why it needs him, and what happens if he says nothing. He should know what is being talked about before he reads the question.
  - **Then the question**, as one clear choice he can answer in a few words ("Run it read-only first, or live on a small repo?").
  - **Then your recommendation** with the reason in one line, so "yes" is a valid answer.
  - **Plain words:** no jargon, and no story numbers or rule names without saying what they are.
  - **Short:** one decision per question, the whole thing readable in under a minute; several questions are numbered and each stands alone.
  - **If a decision is reversible, do not ask him** (Christopher, 2026-11-11). Make the call, record it as an `[assumption]` with a line on how to change it, and carry on. Ask only when a wrong answer is expensive or impossible to undo, or only he can know the answer.
- Every story states: **goal**, **scope** (in and out), a **definition of done** (acceptance criteria anyone can check), and the **repo**.

### 2. Refinement (implementers + tester, planner answering)

- **Off by default since 2026-11-12** (Christopher): the Claude planner writes the story and the senior's spec (Implementation, below) is its only review before work starts; the senior fixes unclear, oversized or mis-linked stories itself as assumptions and decides on system tests. The dispatcher labels new stories `refined` itself. Turn local refinement back on with `"localRefine": true` in the dispatcher's config; the rules below then apply.

- Before anyone writes code, the implementers and the tester review each story **on the issue**: they ask questions, point out gaps, and flag criteria that can't be checked. The planner answers by **updating the story**, not just replying in a comment. Questions only the business can answer, the planner takes to Christopher and records his answer in the story.
- **The tester helps refine the definition of done** until every item in it is specific and checkable; it's the bar the tester will hold everyone to later.
- **The tester decides whether system tests are needed** and, if so, writes the **test plan** on the issue: which scenarios, against what, and what passing looks like. "No system tests needed" is recorded too.
- **Refinement is reading and questioning only** (Christopher, 2026-11-07): no code, no builds, no scratch projects, and short comments. In the first round on petridish #5, agents built trial projects and posted 2,600–6,600-character essays, and one wrote the whole story's code before asking a question.
- A story leaves refinement when its questions are answered and the tester's plan (or "none needed") is on the issue.

### 3. Implementation (implementer)

- **The senior specs every code story** (2026-12-25; from 2026-11-28 it was risky stories only). Before a local implementer starts, the senior puts failing tests on the story's branch (a draft PR). Only a docs story, labelled `documentation` and `no-spec`, skips it. **The spec is acceptance tests at the story's public edge** (what goes in, what comes out) **and the implementer designs the inside; only a risky story gets the senior's skeleton and signatures** (Christopher, 2026-12-23: full skeletons left the local devs 28% of a specced story's lines). The spec is skipped also for stacked stories and the main-red fix. With no cloud provider free, the spec gets one try on the local model; if that fails, it waits 1, 2, 4, then 8 hours between tries while other work goes on. Off entirely with `"specBySenior": false`. Amon Hen's throughput data records lines written by the local models vs. the senior per story (`localLines`, `seniorLines`, `builtBy`, `localShare`).
- **The conn owns story status** (Christopher, 2026-11-28). Agents never set status labels or close or reopen issues; the conn reads status from the story's PR, and the merged PR closes the story ([common.md](agents/common.md)).

- One story at a time, on its own branch off `main` (and its own git worktree when several implementers share a machine). Several implementers may work in parallel, each on a different story. Once the repo's first story has merged, nothing is committed straight to `main`; it changes only by merging a PR. Before that, on a greenfield repo, a few setup commits to `main` (README, spec, scaffolding) are fine.
- **Once the repo is established (its first story has merged), `main` is locked by a GitHub ruleset** (Christopher, 2026-11-07): changes only through a pull request, no force pushes, no deleting the branch. Approvals stay signed comments while every agent shares one account, so the ruleset requires a PR but zero GitHub approvals. Rulesets need repo admin, so Christopher applies it (Settings → Rules → Rulesets → New branch ruleset, target the default branch; agents and Claude can't); the planner reminds him on the feature issue when the first story merges. On Forgejo, branch protection adds the approval count too.
- **Every PR runs a CI build, and it must pass before the PR can merge** (Christopher, 2026-11-07). Until a repo has a CI workflow, there is no CI gate and the conn merges on approvals + test sign-off (petridish #5 merged that way; CI arrives in #9). CI builds and runs all tests on each push to a PR; once a repo has CI, the `main` ruleset lists it as a **required status check**, so GitHub blocks the merge button until it's green. On GitHub the check runs on Mithril's self-hosted runner (next bullet); on Forgejo the same check runs on the Actions runner on Mithril.
- **CI runs on Mithril's self-hosted runners, never on GitHub-hosted minutes, for every repo, new or finished** (Christopher, 2026-11-14). Workflows say `runs-on: [self-hosted, mithril]`. Why: theconn's hosted macOS job used the Free plan's 2,000 minutes in about a day and a half (macOS minutes count 10x), and GitHub then refused every run with "recent account payments have failed or your spending limit needs to be increased"; self-hosted runners cost nothing. A personal account has no shared runners, so each repo gets its own: `hosts/mithril/setup-runner.sh` in [theconn](https://github.com/drainwave-dev/theconn) installs them on Mithril (see [Mithril: CI runners](https://github.com/drainwave-dev/red-book/blob/main/machines/mithril.md#ci-runners)). On a persistent runner, `setup-dotnet` installs into `runner.tool_cache` (`DOTNET_INSTALL_DIR`), tools use `dotnet tool update -g`, and temp files go in `$RUNNER_TEMP`. A CI run that fails in seconds with no steps and a billing annotation is not a red `main`: don't file a fix-main story, fix the billing or the runner.
- **Trunk-based: branches are short-lived** (Christopher, 2026-11-07). A branch lives for one small story and merges back to `main` as soon as it passes review and testing; no long-lived feature branches. Work that isn't ready for users ships to `main` hidden behind a **feature flag** (in a library, kept `internal` or unregistered until it's finished), so a large feature lands as a series of small merges rather than one branch. The planner sizes stories so each branch stays short.
- **Commit each time a worthwhile piece is finished** (not every edit, not one commit at the end) **and push it** to the story's branch, so the business can watch progress (Christopher, 2026-11-07). The bar for a commit is that **it builds**; tests may be red mid-story. The PR is opened when the work is ready for review, but the branch is visible from the first commit.
- **The implementer writes the unit and integration tests.** In these standards an *integration test* uses the real implementations of the classes working together, with mocks only at the system's boundaries (database, network, clock, file system). See [principles.md](principles.md) and the language's testing rules.
- **Scope is frozen once implementation starts** (Christopher, 2026-11-08). The planner doesn't edit a story's scope or definition of done after its branch has commits. New scope becomes a new story or moves to the later story it serves; a change the current PR truly needs goes to the implementer as an explicit PR comment, and reviewers and the tester re-check only that change. Why: on petridish #5 the planner added `nuget.config` and lock files after PR #13 was approved, and the tester rightly refused sign-off; the scope was moved to #9.
- If the implementer finds the scope or definition of done wrong, it **stops**, comments on the issue explaining why, and waits for the planner to update the story. It doesn't change the scope itself or finish a scope it knows is wrong.
- Before asking for review (*Claude's pick*): builds with no warnings, all tests pass, new behavior is tested, public APIs have XML docs.
- **Documentation ships in the same PR, when the change needs it** (Christopher, 2026-11-15). If the change makes any doc wrong or incomplete (README, the repo's `docs/`, rule catalogues and constants lists, XML docs, standards pages), the PR updates it; no separate "docs" stories and no catching up later. A change that touches no documented behaviour needs no doc edit. Reviewers check this like any other part of the diff.
- Opens a PR that links the story (`Closes #12`) and says what changed and how it was tested.

### 4. Review (reviewers, implementer)

- Reviewers check the PR against the story and against the language's standards, including the tests and whether the docs it affects are updated, and leave specific comments marked blocking or not.
- **Approvals needed:** two approvals from two different reviewers, or one from the lead reviewer. A review requesting changes blocks until that reviewer approves.
- The implementer addresses **every** comment (fixes it, or replies with why not) and **resolves each thread itself**; reviewers confirm at re-review.
- **Reviewer wins disagreements.** The implementer may record its objection in the PR, then does what the reviewer asked.

### 5. Testing (tester)

- Starts once review feedback is fixed and approvals are in.
- The tester checks the PR against **each item in the definition of done**, runs the **system tests** from the test plan, and does **exploratory and edge-case testing** beyond the criteria.
- Bugs go back to the implementer as PR comments, with steps to reproduce. Code changed after approval goes back through review before the tester re-tests (*Claude's pick*).
- The tester **signs off** on the PR (an approving review labeled as test sign-off) when the work meets the bar. **No sign-off, no merge.**
- System tests the tester writes live in the repo under `tests/` (e.g. `Drainwave.<Product>.SystemTests`) and run in CI from then on (*Claude's pick*).

### 6. Merge (the conn)

- **Only the conn merges** (2026-12-26; agents merged five PRs themselves that day, three with red CI, and one broke `main` for three hours). It merges when **all** of these hold: approvals in, tester sign-off given, CI green on the PR's head, no conflict. Then it deletes the branch. No agent merges, in any role; their `gh` refuses it.
- **Whoever closes a story cleans up after it** (Christopher, 2026-12-23). Once a story is closed out (merged, done on the issue, or dropped), no PR for it stays open unless it's kept on purpose: label it `keep` with one line saying what it's for. The conn closes any other open PR on a closed story at its next tick, with a comment naming the story; an agent that closes a story itself closes its own other PRs for it first.

### 7. Release (planner)

- The planner decides when merged work warrants a version, picks the SemVer number and tags it (`v1.2.0`). **Tagging publishes only if the repo has a release workflow and the package host trusts it** (PetriDish had neither, so nothing was ever published; see [petridish-retro.md](https://github.com/drainwave-dev/red-book/blob/main/projects/petridish-retro.md)); until then a tag publishes nothing. A release is tracked as a story like any other.

### 8. Retrospective (planner as system refiner, whole team)

- After a **large feature** ships (the planner judges when a body of work counts), the planner reviews how the system performed with everyone who worked on it: implementers, reviewers and the tester.
- **Observations along the way:** because every session starts fresh, a session posts its observation as its last act, on the feature issue and tagged with its role: what slowed it down, what trap it found, what it would change. At most one per session, none for a routine session, and an existing observation for the same story is edited rather than reposted (2026-11-07, after the first refinement round filled #1 with repeats). These are each role's memory across the feature.
- It's grounded in the forge record, not impressions: review rounds per PR, bugs the tester found, stories that went back to planning, disputes, time stories sat waiting, CI failures, plus the observations.
- **The team discusses it on a retrospective issue, in rounds,** run by the planner:
  1. Each role posts its feedback, drawn from its observations.
  2. Each role reads the others' and replies: agrees, pushes back, or builds on a point.
  3. More rounds while a thread is still producing something new; the planner calls the end.
  4. The planner summarizes the discussion.
- The forge thread is the record, so this works with one model taking turns in each hat; a live multi-agent conversation can be added later if the harness supports it, with the same rules.
- The planner then **proposes changes, each with its reasoning**: to these standards, to a language's standards, to story sizing, or to which model fills which role.
- The planner brings the proposals to the business: **Christopher reviews them and decides.** Accepted changes go into the standards like any other edit; rejected ones are recorded on the issue with why.

## The dispatcher

**A dispatcher on Mithril starts every session; nobody pastes `session.sh` commands any more** (Christopher, 2026-11-07). It reads GitHub every 2 minutes and starts the session each story needs next. Code: **TheConn**, [drainwave-dev/theconn](https://github.com/drainwave-dev/theconn) `src/dispatch.cs` (moved from arda-ops 2026-11-11); how to run it: [machines/mithril.md](https://github.com/drainwave-dev/red-book/blob/main/machines/mithril.md#agent-dispatcher).

What it reads, so agents must keep writing exactly this:

| Signal | Written by |
|---|---|
| `Depends on: #n, #m` (or `none`) as the story body's first line: needed before it starts | planner |
| `Merges after: #n` on the next line: built in parallel, merged only after #n | planner |
| Signed comments, `**[dev 2]**`, `**[tester]**`, `**[planner]**` on the first line | everyone |
| `**[dev N]** Approved` / `**[dev N]** Changes requested` as a verdict's first line | reviewers |
| `**[tester]** Test sign-off` as the sign-off's first line | tester |
| `refined` label when refinement is done | planner |
| PR body starting `**[dev N]**` and containing `Closes #n` | implementer |
| `needs-business` label: the team leaves the story and its PR alone. For questions only Christopher can answer | planner, senior, Christopher; the dispatcher only after the senior's sessions are used up, and it retries its own flag (below). Never the lead dev |
| `assumption` label: a reversible call was made and recorded; non-blocking, for Christopher's review | anyone; Christopher removes it once reviewed |
| `one-approval` label on a PR or its story: one approval is enough whatever its size | Christopher |
| `keep` label on a PR: stays open after its story closes (with a one-line reason why) | anyone |

What it starts, per story:

| State on GitHub | Starts |
|---|---|
| A dependency hasn't started refining | nothing (`waiting`) |
| Refinement not started and 3 or more refined stories already wait for a dev | nothing (`waiting`): refinement runs at most `readyAhead` (3) stories ahead of the builders (Christopher, 2026-11-08) |
| Not `refined` (every dependency at least refining), fewer than three devs or no tester have posted | the missing ones, all at once, each a fresh identity |
| All posted, comments newer than the planner's last | planner answers, ends with `refined` or `needs-business` |
| `refined`, dependencies closed, no PR | a free dev implements (the same dev again if it had started) |
| The loop guard fires on a refined story (the same identity started the same job 4+ times since the last flag), or the same kind of session fails twice in a row | **the senior**, same as the row below, instead of a flag. The senior gets up to `seniorMaxPerStory` (3) sessions per story between real flags; from the second one on it **finishes the story itself** (every DoD item, green) instead of handing back to the implementer, and it resolves conflicts with main. Only when those are used up is the story flagged `needs-business` (Christopher, 2026-11-09; cap raised from one session 2026-11-11 after #28 and #29 reached him and the board sat idle overnight) |
| Its implementer restarted for no progress twice since its last real push | **the senior: Claude** (Claude Code, headless) for one session in the story's worktree, capped at `seniorBudgetUsd` (US$5): get it building and its tests passing, push, post a `**[senior]**` comment; then the implementer carries on |
| `needs-business` that the dispatcher added for a team problem (a loop or failed session the senior couldn't fix) | after `flagRetryHours` (4) the dispatcher removes it and the team tries again with a fresh senior allowance, at most `flagRetries` (2) times per story in 48 h; then it stays for Christopher (2026-11-11) |
| `needs-business` added by a lead-dev check-in | the dispatcher removes it and sends the story to the senior, who settles the question as an assumption or puts the label back with the one question for Christopher (2026-11-11) |
| Claude's usage limit turns a senior session away | not a failure and not one of the senior's goes: the story goes back in the senior's queue and no senior session starts until the window resets. The senior also waits when Claude reports its 5-hour window over `seniorMaxUtil5h` (80%) or its weekly window over `seniorMaxUtil7d` (90%), so the rest of the subscription stays Christopher's (2026-11-11) |
| A senior comment ends `Left: nothing` and the story's draft PR isn't red | the dispatcher marks the PR ready itself; no wrap-up session. On a repeat visit the senior marks it ready itself (2026-11-11) |
| A ready PR is behind `main`, nobody is working on the story and its worktree holds nothing unpushed | the dispatcher asks the forge to merge `main` in (`update-branch`); a merge waits while CI runs on the new head (2026-11-11) |
| A model answers 500 ("Compute error") | the session goes back on the board uncounted, new starts pause 5 min, and the dispatcher unloads that model through llama-swap so it restarts clean (`swapUrl`, `modelRestartCmd`) |
| PR that conflicts with `main` | the implementer merges `main` in and resolves (first, before review or test); the push sends it back through both. After two starts that don't clear it, the senior takes the PR's branch |
| PR, fewer approvals than needed (one for a small PR, else two), or a changes request still standing | reviewers: any devs but the implementer; the implementer addresses changes requested; a changes request answered without a push goes back to its author |
| Two fresh approvals and no open changes request (or Christopher's GitHub approval) | a tester; the implementer fixes a report without sign-off |
| Tester sign-off standing, `Merges after` and `Depends on` stories merged | the conn merges |

**PR work before new dev work** (Christopher, 2026-11-09): if any merge, conflict fix, review answer, bug fix, test or review is waiting for a seat or a free dev, no implement or refine session starts until it has one. When seats are scarce, in-flight work goes first: merge, fixes, test, review, planner answers, implement, refine, oldest story first. **Seats are capacity, not people, and capacity adjusts itself** (Christopher, 2026-11-07): the dispatcher keeps adding sessions for whichever model has work (devs and reviewers on the 27B, testers and the planner on Flash) until Mithril's telemetry says the GPU can't keep up: a request waiting over 90 s for its first token, that model's requests running under 30% of their solo speed (batching normally halves per-request speed, so half would stop it too early), or under 8 GB memory free. Two per model are always allowed; above that it adds one per model per tick and measures again. A ceiling of 12 is only a safety net, and never blocks a model's minimum. **No starvation:** once a job is held for capacity, no other model grows past its minimum that tick, so the held job gets the next free capacity. Names (dev 4, tester 2) are made as needed; a name is busy only while a session runs under it. One planner, since it owns scope. **Reviews don't wait for busy devs:** any dev session that didn't implement the PR can review, so review is limited only by capacity, and reviews outrank new implementation when capacity is short. **Long sessions are judged by progress, not the clock** (Christopher, 2026-11-08). An implementer session that keeps pushing commits runs as long as the story needs (safety cap 6 h). After 20 min without a push or comment of its own, the **lead dev** (on Flash, [lead-dev.md](agents/lead-dev.md)) checks in on the story with concrete direction, which the implementer reads after its next push; **the check-in decides what happens next** (Christopher, 2026-11-08: good work should carry on in the same session). The lead dev ends its comment with `Verdict: progressing` or `Verdict: stuck`. Progressing *and* a new commit since the check-in started keeps the same session going (Christopher, 2026-11-08: edits and probes alone don't count; on #2 the lead dev said "progressing" four times while nothing was committed), with the next check-in 20 min later; at most twice without a push, since unpushed work blocks every story that stacks on it. Stuck, an unchanged worktree, no verdict within 25 min, or a third check-in without a push stops the session and restarts it, not flagged. **Before the restart the dispatcher saves the work** (2026-11-08): it commits the implementer's worktree as it stands, pushes the branch and opens a **draft PR** if there is none. A draft stays with its implementer (no review or test) until the implementer marks it ready with `gh pr ready`; stories that depend on it can stack on it meanwhile. The next session is told to pull, fix what doesn't compile and push within 10 minutes. A session that hasn't talked to its model for 20 min is treated as hung and stopped. Every session start and end goes in a ledger on Mithril (`~/.agent-team/ledger.csv`). A failed refinement, review or check-in (timeout, stall, nothing posted) just goes back on the board for another identity. Any other session that times out or changes nothing on GitHub isn't retried (a refused tool call is only noted if the session still got its work done): the dispatcher labels the story `needs-business` with a `**[dispatcher]**` comment. So does one job kind starting on a story too often (reviews 10, refinement 6, anything else 4) since the last check-in. Christopher removes `needs-business` to let the team carry on.

**Evening changes (Christopher, 2026-11-08: "do all of these"):**
- **Build before the WIP save.** Before it commits a stopped implementer's worktree, the dispatcher runs the repo's build there. The draft is titled `WIP (red)` when it doesn't build, its body and commit list the errors, and the next session's first message carries those errors with the order to fix exactly them first.
- **Installed APIs, not remembered ones.** Before every session that touches code (implement, review, test, check-in, fixes, senior) the dispatcher writes the public API of every package the repo restores to `~/.agent-team/api/<PackageId>/<version>.txt` (`api-surface.cs`, read from the DLLs, skipped once written) and tells the session to grep it. [Library facts](dotnet/csharp.md#library-facts-the-models-get-wrong) (.NET) stays for the traps a listing doesn't show.
- **Senior escalation** (row above): automatic, measured in the ledger (`escalate`), off with `seniorAfter: 0` in `config.json`, skipped if Claude Code isn't installed on Mithril.
- **WIP titles:** the dispatcher's WIP-save draft PR is titled `WIP: …`; once the PR leaves draft the dispatcher drops the prefix, so it never reaches main's history (#42 and #45 merged as `WIP: …`, 2026-11-10/11).
- **Throughput** every 10 min to Amon Hen (merges per day, hours from first dev start to merge, check-ins, restarts, senior sessions, outside commits).

## The Delivery Lead

Christopher, 2026-12-23: many conn problems came from **mechanical rules where a tradeoff needed judgment** (a feature showed blocked for ten hours after its cause closed because only its resting planner could clear it; 18 stories waited for 4 seats ranked only by age; one PR conflicted four times on the same line and nobody changed the order). The Delivery Lead makes those calls; the conn keeps doing the mechanics.

| | Planner | Delivery Lead | Conn |
|---|---|---|---|
| Scope | one feature (objective) | across features | everything, mechanically |
| Decides | the stories, their scope, order and dependencies inside its feature; releases; retrospectives and process changes (system refiner) | the order across features when seats are short, holds and releases, clearing a stale blocker on any objective, resequencing colliding stories | seats, caps, merges, the board, holds' expiry |
| Writes | stories and comments on the forge, the objective's facts | calls as data, each with a one-line reason; nothing on the forge | the board, labels, sessions |
| Asks the business | questions inside its feature | tradeoffs between features | never |

- **Where its job ends and the planner's begins:** if a call needs a new story, a changed scope or a new dependency line, it's the planner's; the Delivery Lead holds the work and says why, and the planner acts on its next run. A blocker the Delivery Lead clears is one whose cause is visibly gone (the story it names closed, the PR it names merged); it never clears a business decision.
- **Priorities are the business's.** It orders work *within* them; the conn enforces that a lower-priority story never takes a seat ahead of a higher one, whatever the ranking says.
- **Every call has an end.** A hold ends when the story it waits on merges or closes, or after at most 24 hours; the next run decides again.
- **Seen, but sparing** (Christopher, 2026-12-23: "only when something is good for me to know"): a line goes to the conn's "what happened" panel when the order across features changed, a chain was held or released, a blocker was cleared, stories were resequenced, it needs him, or a run was skipped. A run that changes nothing posts nothing.
- **It runs** about hourly and when something calls for it (a story a blocker names closes, many stories wait for seats, the same change conflicts twice), one run at a time, inside the cloud caps. Off, or with no cloud provider free, the conn's own rules run as before.
- Its prompt: [agents/delivery-lead.md](agents/delivery-lead.md).

## Rules between roles

- **The implementer never reviews or tests its own PR** (a different session in that role is fine, even of the same model; see [Models and hats](#models-and-hats)). One actor may hold several roles across stories, and the planner may also review or test, but on any one PR the implementer is only the implementer.
- **The forge is the only channel.** Refinement, review and test findings all happen in issue and PR comments; nothing is agreed anywhere else.
- **The planner is the only link to the business.** Implementers, reviewers and testers raise business questions through the planner.
- **Temperaments (experiment, 2026-11-08; paused the same day** while one looping story swamped the comparison: `TemperamentsOn` in `dispatch.cs`). Each name keeps one temperament, added to its session message by the dispatcher: dev 1, 4, 7… **bold** (ship the simplest working version, let review/CI/tester catch the rest); dev 2, 5, 8… **balanced**; dev 3, 6, 9… **methodical** (think the design through, cover the main edge cases, no gold-plating). Tester is balanced, tester 2 bold. Compare by name in the ledger and on the forge: time to PR, review rounds, bugs found after merge.
- **Pushes don't reset reviews or sign-off** (Christopher, 2026-11-08: "we trust each dev to reset the counter themselves"). An approval and the tester's sign-off stand after later pushes. Whoever thinks a change needs another look resets it with a comment: **`Re-review requested`** (clears approvals) or **`Re-test requested`** (clears the sign-off). The implementer posts these when a push changes behaviour after approval; a reviewer withdraws their own approval by posting Changes requested; a changes request stands until its reviewer approves.
- **Review scales with size** (Christopher, 2026-11-08): a PR of 150 reviewed lines or fewer (lock files and other generated files not counted) needs one approval; larger PRs need two. The tester's sign-off is needed either way.
- **Stacked stories** (Christopher, 2026-11-08). A story whose only unmerged dependency already has an open PR is built on that PR's branch instead of waiting for the merge, and its own PR merges only after the dependency. After each push the dev re-checks the PR it branched from: new commits get merged in, and a change to something it relies on gets adapted to and noted on its story. Once the dependency merges, the dev merges main instead. **A new story stacks only on a PR whose checks are green** (Christopher, 2026-11-08: #3 stacked on #2's red WIP draft and was told to fix #2's errors itself, so two devs fixed the same thing on two branches); until then it waits as `ready`. A story already stacked keeps its branch, and never fixes its base's build: that's the base implementer's job.
- **Change installed things at their source** (2026-12-08). Anything installed on Mithril (agent prompts in `~/.config/opencode`, scripts in `~/bin`, launchd jobs, standards copies) is a build of a file in a repo. Edit that source file, never the installed copy: the next deploy overwrites the copy and the change is lost (#1315's reviewer section, done on the copy, vanished on Dec 6 and stalled the review milestone). If the source is out of your reach (red-book is private to agents), say so on the story with the exact file and change, and leave the story open.
- **Decide, don't wait** (Christopher, 2026-11-08). Reversible calls are made by whoever hits them and recorded as an `**[assumption]**` comment plus the non-blocking `assumption` label, for Christopher's later review. `needs-business` is only for decisions that are expensive to undo (anything released or published, money, accounts, security, legal beyond a standard OSS license, or contradicting Christopher). Example that should not have blocked: the petridish license on #10.
- **Everyone owns quality.** Within that: **reviewer wins** code disagreements, **the planner owns scope** (within what the business decided), and **the tester holds the work to the definition of done** and decides at sign-off whether it's met.

## Left to judgment

Christopher has no preference; actors choose sensibly and stay consistent within a repo.

- Branch names (suggested: `type/<story>-short-description`, e.g. `feature/5-skeleton`).
- Commit message style (keep the AI trailers from [CONVENTIONS.md](https://github.com/drainwave-dev/red-book/blob/main/CONVENTIONS.md#who-wrote-what): `Model`, `Tool`, `Machine`, `Session`).

## Open items

- [x] **Forge: GitHub now, Forgejo later** (Christopher, 2026-11-07). On GitHub all agents share one machine account, and GitHub won't let an account approve its own PR, so **approvals and test sign-off are signed PR comments** (`**[reviewer]** Approved`, `**[tester]** Test sign-off`) and the merge rule is enforced by the prompts. On Forgejo ([projects/forge.md](https://github.com/drainwave-dev/red-book/blob/main/projects/forge.md)) each role gets its own account and branch protection enforces approvals, sign-off and green CI.
- [x] GitHub machine account **`drainwave-agents`** (2026-11-07): collaborator with Write on each repo the team works in (petridish first); classic token (`repo`, `read:org`, 90 days, note "mithril agents") signed into `gh` on Mithril, which git also uses for pushes. Fine-grained tokens can't reach repos the account only collaborates on, so the token is classic; it still only reaches repos it was added to.
- [ ] How actors get assigned: does the planner assign stories, or do implementers and testers claim them?
- [ ] How refinement is run between agents: when a story counts as refined if no one has questions, and how long to wait for answers.
- [ ] How reviewers and the tester are summoned (forge review request, label, scheduled sweep).
- [ ] Provenance files per AI session in code repos ([HANDOFF.md](https://github.com/drainwave-dev/red-book/blob/main/HANDOFF.md) step 5), and whether each role writes its own.
- [ ] Whether agents also log to red-book, or the forge history alone is enough.
