---
name: is-this-an-app
description: "Use this skill when a founder has a new product idea and is about to build it, to decide what form it should take: a web app, mobile app, browser extension, automation, agent skill, API, or no build at all. Also use for 'is this an app,' 'should this be a SaaS,' 'web app or Chrome extension,' 'could this just be a Zapier or a GPT,' or 'I want to build an app that...' Scores the idea on a 14-dimension matrix and returns the best form, the code and infrastructure it needs, and the build risk. Not for testing whether anyone wants the idea (use validate)."
metadata:
  version: 1.1.0
---

# Is this an app?

Not every idea needs to be a full web app. This skill scores a new idea on a 14-dimension weighted matrix and recommends the form the idea should take, before the founder builds anything.

## Step 1 — Get the idea

If the founder has not described the idea, ask what it does, who it is for, and how they will use it.

## Step 2 — Score the matrix

Read `references/matrix.md`. Score each of the 14 dimensions 0–5 against its anchors. Use the test question for each dimension to score consistently.

If you cannot score a dimension from what the founder said, ask. If the founder wants an answer now, make your best guess and mark that score as a guess.

## Step 3 — Work out the weighted total

Use the points table in `references/matrix.md`. For each dimension, look up the points for its score. The table already applies the weights, so do not multiply anything yourself.

Write out one row per dimension with a running total, then round the last running total to a whole number:

```
| Dimension | Weight | Score | Points | Running total |
|---|---:|---:|---:|---:|
| Interface essentiality | 15% | 1/5 | 3 | 3 |
| Agent substitutability (reversed) | 10% | 5/5 | 0 | 3 |
| Visual / spatial dependence | 10% | 1/5 | 2 | 5 |
```

Include all 14 rows. Never state a total without the rows that produce it.

The total is out of 100. A higher total means the idea leans more toward a standalone app.

Two dimensions count in reverse: agent substitutability and distribution-context fit. A high score on either one argues against a standalone app, so their points go down as the score goes up. The table handles this.

## Step 4 — Decide the form

For each dimension, read the directional signal for its score in the matrix. When signals point to different forms, the signal from the higher-weight dimension wins. The signals make the decision. The weighted total supports the decision, but it does not make it.

Name one specific form, for example "a portable agent skill packaged as a plugin," not "some kind of tool."

## Step 5 — Write the answer

Use this format:

```
IS THIS AN APP?
<Yes, No, or a short qualified answer>

Best form: <one specific form>
Interface: <where the user meets the product>
Code required: <how much code, and what it does>
Infrastructure required: <what must run>
Useful extra: <one small addition that adds value without changing the form>
Possible later addition: <what could come later, and why>
Build risk: <what building a heavier form than this would add, and how little it would add to the core value>
```

Below the answer, show the table from Step 3. Add a column with the directional signal that each score triggered, and mark any guessed score as a guess. The founder can then see which scores drove the answer and challenge any of them.

## Step 6 — Save and hand off

Ask the founder how they want the answer saved. The default is a Markdown (`.md`) file in a directory the founder names. Do not choose the directory yourself, because the founder decides where their files live. If the founder does not want it saved, skip this step.

Then offer the next step:

- No evidence yet that anyone wants the idea → `validate`
- Evidence exists and the form is chosen → sell the first 10 by hand (`first-customers`), then `build`

## Example

User says: "I want to build a tool that scores a new product idea against a decision matrix and tells founders what form to build."

Result:

```
IS THIS AN APP?
No.

Best form: portable agent skill packaged as a plugin.
Interface: the user's existing agent conversation.
Code required: essentially none.
Infrastructure required: none.
Useful extra: explicit /is-this-an-app invocation.
Possible later addition: a small public website solely for discovery, explanation, and demonstrating the matrix—not because the product requires a website.
Build risk: turning the framework into a questionnaire SaaS would add accounts, persistence, UI, hosting and maintenance while contributing almost nothing to its core value.
```

Then the score table, with the directional signal for each score.
