# Workflow — Ship a Feature

Start to finish, with AI at the steps where it helps and out of the way at the
steps where it does not.

---

## The shape

```
1. CLARIFY    →  2. PLAN     →  3. BUILD
                                    ↓
6. SHIP       ←  5. DOCUMENT  ←  4. REVIEW
```

The mistake is starting at 3. You get code that solves a problem adjacent to
the one you had.

---

## 1 · Clarify

Before any code. Ten minutes here saves a day later.

```
I want to build {{FEATURE}} for {{PROJECT}}.

Before proposing anything, ask me the questions you need answered to avoid
building the wrong thing. Ask about scope, edge cases, and what happens when it
fails.

Do not propose a solution yet.
```

That last line is doing the work. Without it you get a design based on
assumptions you never got to correct.

## 2 · Plan

```
Here are my answers: {{...}}

Produce an implementation plan:
1. Files to create or change, and what each does
2. The order to build them, and why that order
3. What could go wrong at each step
4. What I should test

Do not write code yet. If any part of my answers is contradictory, say so.
```

**Read the plan before continuing.** A wrong plan is cheap to fix; wrong code
built on it is not.

## 3 · Build

One piece at a time, in the plan's order.

```
Implement step {{N}}: {{DESCRIPTION}}.

CONSTRAINTS
- Match the existing style in {{FILE}}
- Do not change anything outside {{SCOPE}}
- Comment only where the reason is non-obvious. No comments restating the code.
- If you need something you cannot see, ask
```

**Commit after each step.** Small commits are what make a bad step reversible.

## 4 · Review

Before you look at it yourself — a second pass catches different things:

```
Review this as a senior engineer who did not write it.

Look for: edge cases not handled, errors swallowed silently, anything that
breaks if input is null/empty/enormous, security issues, anything that will
confuse someone in six months.

Separate MUST FIX from PREFERENCE. Do not restate what the code does.
```

## 5 · Document

```
Update the docs for this change:
1. README -- only if behaviour a user sees changed
2. CHANGELOG entry describing the CONSEQUENCE, not the implementation
3. A commit message: type(scope): subject, with a body explaining why

Do not invent anything you cannot see in the diff.
```

## 6 · Ship

Here the AI stops and you take over.

```bash
npm run verify          # or your equivalent
git add -p              # read every hunk
git commit
git push
```

---

## What to keep AI out of

| Step | Why |
|---|---|
| **Deciding what to build** | It optimises for a plausible answer, not the right one for your business |
| **Judging whether tests pass** | Run them. A model reporting success is not success |
| **The final push** | You are accountable for what lands |
| **Security decisions with real consequences** | Rotating a key, changing permissions, publishing |

---

## The habit

Steps 1 and 2 feel like delay. They are the whole difference between a feature
that ships and one that gets rewritten twice.

If you skip anything, skip 4 — not 1.
