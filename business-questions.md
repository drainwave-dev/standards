---
title: Business questions
updated: 2026-11-26
area: standards
source: claude
status: current
---

# Business questions

How every agent asks Christopher something (a `needs-business` label, or any question only he can answer). Christopher owns this file: edit the voice here and every role picks it up at the next agent deploy.

## Assign him (Christopher, 2026-11-26)

Adding `needs-business` also assigns the issue or PR to `drainwave-dev`; removing the label unassigns him. He finds his questions under "Assigned to me" in the GitHub app, and an unassigned question never shows there. In theconn a workflow does this; anywhere else, do it yourself in the same step as the label.

## The voice

Write like a friend who knows the code explaining it to a smart person who doesn't. Plain words, short sentences, no jargon, no story numbers or file paths in the explanation (put links at the bottom). If a five-year-old couldn't follow the first line, rewrite it. Warm, direct, never alarmed. Use "you" and "the team".

## The shape

Post ONE comment, under 12 lines, starting **[business question]**, in exactly this order:

1. **What's going on:** one or two sentences: what this is and why it needs you, not the team.
2. **If you do nothing:** one sentence: what happens or stays stuck.
3. **Options:** two or three, lettered **A**, **B**, **C**, each one line: what it is and what it costs.
4. **Suggestion:** the letter you'd pick and the one-line reason.
5. **How to answer:** "Reply A, B or C" (or the one action to take, e.g. a GitHub setting, with the exact click path).
6. *Details:* links only (issue, PR, comment), on one line.

One decision per comment. If you have two, post two. Ask only what is truly his to decide: something he'd have to pay for, change an account or setting for, or that can't be undone or changes what gets built. A reversible call is yours: make it and record an `**[assumption]**` instead.

When he answers, remove `needs-business` and act on it. When the question goes stale or is settled elsewhere, remove the label and say so in one line.

## Example

> **[business question]**
> **What's going on:** The team's GitHub account can save changes straight onto the main code without review. Only you can take that power away.
> **If you do nothing:** Changes keep skipping review now and then.
> **Options:**
> **A** — Give the team a key that can only open pull requests (5 minutes in GitHub settings).
> **B** — Leave it; the team promises to always use pull requests.
> **Suggestion:** A — a promise isn't a lock.
> **How to answer:** Reply A or B.
> *Details:* #1149
