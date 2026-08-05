# Debugging with Claude

COCDR applied to the task you do most.

---

## The mistake everyone makes

> "This is broken, fix it" + paste 400 lines

You get a guess. Sometimes a good one. Often a plausible change that moves the
bug rather than removing it, because the model was never told what "working"
looks like or what you already ruled out.

---

## The prompt

```
CONTEXT
Stack: {{language, framework, versions}}
What this code does: {{one sentence}}
What changed recently: {{deploy, dependency bump, config change, nothing}}

WHAT I EXPECT
{{specific behaviour}}

WHAT ACTUALLY HAPPENS
{{exact behaviour, exact error message, verbatim}}

WHAT I HAVE ALREADY RULED OUT
{{list — this is the part people skip and it is the most valuable}}

REPRODUCTION
{{the exact steps, or "intermittent, roughly 1 in 20 requests"}}

CODE
{{the smallest piece that still shows the problem}}

OBJECTIVE
Identify the root cause. Not a workaround.

CONSTRAINTS
- Do not rewrite unrelated code
- Do not change the function signature -- {{N}} callers depend on it
- If you need to see another file to be sure, ASK. Do not assume its contents.
- If more than one cause is possible, list them ranked by likelihood

DELIVERABLES
1. Root cause in two sentences
2. The minimal fix
3. Why it broke now if the code is old
4. One test that would have caught it

REVIEW
Before answering: state anything you assumed about code you cannot see.
```

---

## Why each part earns its place

| Section | Prevents |
|---|---|
| **What you ruled out** | Being handed the three things you already tried |
| **Exact error, verbatim** | A diagnosis of a different error. Do not paraphrase — the wording matters |
| **What changed recently** | Hunting through stable code when a dependency bumped |
| **"Ask, do not assume"** | Confident answers built on invented file contents |
| **"Why now?"** | Fixing the symptom while the real cause stays |
| **A test** | The same bug returning in six weeks |

---

## The follow-up that matters

When you get a fix, before applying it:

```
Explain why the original code was written the way it was. If you cannot think
of a reason, say so -- that tells me whether this was a mistake or a tradeoff
someone made deliberately.
```

Plenty of "obviously wrong" code is load-bearing for a reason nobody documented.
This question surfaces it before you break something else.

---

## When it still gets it wrong

Give it the result and narrow the search:

```
That fix did not work. Now: {{what happens instead}}.

Do not propose another fix yet. First, list 5 things that could cause this,
ranked by likelihood, and tell me what evidence would confirm or eliminate each.
```

Turning it from guessing into a diagnostic process is usually the unlock.
