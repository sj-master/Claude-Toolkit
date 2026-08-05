# COCDR — The Prompt Framework

**Context · Objective · Constraints · Deliverables · Review**

Ten minutes to read. It changes how you write every prompt after it.

---

## The problem it solves

Most bad AI output is not a missing magic word. It is a missing piece of
information the model had no way to guess.

You asked for a "professional email." It wrote something formal and generic,
because you never said the recipient is a friend who is also your client, that
you are declining work without burning the relationship, or that it must be
under 150 words.

The model produced a reasonable answer to the question you actually asked. The
question was incomplete.

COCDR is a checklist for making it complete.

---

## The five parts

```
CONTEXT       What does it need to know that it cannot see?
OBJECTIVE     What does "done" look like, specifically?
CONSTRAINTS   What must it NOT do?
DELIVERABLES  What exact artifacts do you want back?
REVIEW        How will you judge whether it worked?
```

You will not need all five every time. You will need more of them than you
currently use.

---

## 1 · Context

**What the model cannot see.**

It does not know your industry, your customer, your codebase, your history with
this problem, or what you already tried. Anything load-bearing that lives only
in your head has to be stated.

| Weak | Strong |
|---|---|
| "Write a follow-up email." | "Write a follow-up to a prospect who asked for pricing two weeks ago and went quiet. We have spoken twice. They liked the work but mentioned budget approval was slow." |
| "Fix this function." | "This function runs on every keystroke in a search box. It was fine at 100 records and is now slow at 50,000. Same signature — three other files call it." |

### The test

Could a competent stranger do this task with only what you wrote? If not, the
missing piece belongs in Context.

### What people leave out most

- **Who the audience is.** Writing for a CFO and writing for a developer are
  different tasks with the same subject.
- **What already failed.** Otherwise you get the thing you already tried.
- **The constraint that is not technical.** Budget, politics, a deadline, a
  person who has to approve it.

---

## 2 · Objective

**What "done" looks like, in terms you could verify.**

Vague objectives get vague results. This is where most prompts are lost.

| Weak | Strong |
|---|---|
| "Make it better." | "Cut it to 200 words without losing the three pricing points." |
| "Help me with my resume." | "Rewrite my experience section so a hiring manager for a backend role sees API design and database work in the first two lines." |
| "Explain this code." | "Explain what this does to a junior developer who knows Python but has never seen async." |

### The test

Could two people disagree about whether the result met the objective? Then it
is not specific enough yet.

---

## 3 · Constraints

**What it must not do.**

This is the most-skipped section and the one that most improves output. A model
without constraints defaults to average — average length, average tone, average
structure — because average is the safest guess.

Useful constraints:

- **Length** — "under 150 words", "exactly 5 bullets", "one page"
- **Tone** — "direct, no corporate softening"
- **Format** — "markdown table", "plain prose, no headings"
- **Forbidden** — "do not use: leverage, robust, seamless, unlock, elevate"
- **Scope** — "do not change the function signature"
- **Honesty** — "if you are not sure, say so rather than guessing"

### The one worth adding to almost everything

```
If you do not have enough information, ask me before proceeding.
Do not invent facts, figures, quotes, or sources.
```

Models fill gaps by default, and a plausible invented statistic is worse than
a blank, because you might not catch it.

---

## 4 · Deliverables

**The exact artifacts you want back.**

Say what, how many, and in what form. Otherwise you get one blob of prose you
then have to reorganise yourself.

| Weak | Strong |
|---|---|
| "Give me some ideas." | "Give me 5 options as a table: Idea, Effort (S/M/L), Main risk. Then recommend one and say why in two sentences." |
| "Write the docs." | "Produce: (1) a README with quickstart, (2) a CHANGELOG entry for 1.2.0, (3) three commit messages in Conventional Commits format." |

### The pattern that works

> "Produce three things: 1) …, 2) …, 3) …"

Numbering them makes an omission obvious to you and to the model.

---

## 5 · Review

**How you will judge the result — stated up front.**

Two ways to use it, and they compound.

**Tell it your standard:**

> "I will judge this on whether a non-technical client could read it without
> asking a follow-up question."

**Ask it to check its own work:**

> "Before you finish: re-read your answer and list anything you asserted that
> you cannot verify from what I gave you."

That second one catches invented details more reliably than telling it not to
invent them.

---

## A full example

**Before** — one line, and it will produce something generic:

> Write a project update email.

**After** — COCDR applied:

```
CONTEXT
I run a small software studio. This is a monthly update to a client whose
project is two weeks behind because their team was slow returning content, not
because of us. The relationship is good and I want to keep it that way. They
are non-technical.

OBJECTIVE
An email that states the delay clearly, is honest about the cause without
blaming them, and gets the outstanding content moving this week.

CONSTRAINTS
- Under 200 words
- Plain language, no technical terms
- Do not apologise for something that is not our fault
- Do not use: circle back, touch base, leverage, synergy
- No bullet lists — this should read like a person wrote it

DELIVERABLES
1. The email
2. A one-line subject
3. Two alternative closing sentences, one warmer, one firmer

REVIEW
It works if the client reads it, does not feel blamed, and replies with the
content. Flag anything that reads as passive-aggressive.
```

The second prompt is longer. It also produces something you can send, which the
first one does not.

---

## When to use the whole thing

Not every time. That would be exhausting.

| Situation | Use |
|---|---|
| Quick question, throwaway answer | Just ask |
| You will use the output for real work | **O + C** at minimum |
| Anything a client or your boss will see | **All five** |
| A task you will repeat | **All five, saved as a template** |

The rule of thumb: **the cost of writing the prompt should scale with the cost
of the output being wrong.**

---

## Debugging a bad result

When output disappoints, the fault is almost always locatable:

| The output was… | Missing piece |
|---|---|
| Generic, could apply to anyone | **Context** |
| Right topic, wrong thing | **Objective** |
| Too long, wrong tone, wrong format | **Constraints** |
| Right content, unusable shape | **Deliverables** |
| Confident and wrong | **Review** |

Do not rewrite from scratch. Identify which letter is missing and add that.

---

## Making it reusable

Once a prompt works, save it with the specifics turned into blanks:

```
CONTEXT
I run {{BUSINESS}}. This is a {{CADENCE}} update to {{CLIENT}} about
{{SITUATION}}.

OBJECTIVE
{{WHAT DONE LOOKS LIKE}}

CONSTRAINTS
- Under {{N}} words
- {{TONE}}
- Do not use: {{BANNED WORDS}}

DELIVERABLES
1. {{ARTIFACT}}
2. {{ARTIFACT}}

REVIEW
{{HOW YOU WILL JUDGE IT}}
```

That is what the [`prompts/`](../prompts/) folder is — COCDR applied to specific
recurring tasks and saved.

---

## Why it is five and not one

Every part maps to a distinct way output goes wrong:

- No **Context** → generic
- No **Objective** → confidently off-target
- No **Constraints** → average
- No **Deliverables** → an unusable shape
- No **Review** → plausible and unverified

Each letter closes one failure mode. That is the whole design.

---

*Part of the [Claude Toolkit](../README.md) · PHX Academy*
