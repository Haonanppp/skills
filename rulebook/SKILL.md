---
name: rulebook
description: "Look up the project's standing rules before acting on one, and record a decision the user just made. Use when a task depends on a rule the user decided earlier, when the user decides or changes a rule, or for /rulebook."
---

A project's decisions live as plain text in three layers. The rulebook holds the rules in force. The record holds what the user said. Tests and checks enforce what can be enforced.

The project's CLAUDE.md names the rulebook's directory. If it names none, ask where it goes.

```
<rulebook>/index.md      one line per theme: its file and what it covers
<rulebook>/<theme>.md    the rules in force for that theme
<rulebook>/record.md     numbered, dated entries with the user's words; append only
```

## A rule

```
### <short name that says what the rule is about>
When: <the situation>
Do: <what happens>
Scope: <only if narrower than the theme>
Except: <only if there is one; a long exception is its own rule, linked here>
Under: <the more general rule this one follows, if any>
Enforced by: <the test or check>, or omit when it rests on judgement
Record: <entry numbers>
```

- One rule says one thing. If a rewrite makes it say two, split it.
- It reads alone: no "as above", no history, no dates, present tense.
- Every line is short. The test: someone who reads only this rule can act on it.

## Look up

1. Read `index.md` and pick the theme. A specific case is often governed by a general theme; open that one too.
2. Read the theme file whole. Follow each `Under:` link.
3. For an exact name (an identifier, a label, a product name) search the rulebook's text.
4. Do not open `record.md` to look up a rule. Open it only to confirm what a rule means or to trace where it came from.
5. Say in one line which themes you read. If no rule covers the case, say so and ask the user. Never fill the gap with a guess.

## Record a decision

1. Append the user's words to `record.md`, verbatim and in their language, with the next number and the date.
2. Look up the rules it touches. Add a new rule, or rewrite the changed rule whole. Never append to a rule.
3. If the decision collides with a rule the user did not mention, stop and ask.
4. If the rule can be enforced, write the test or check, and name it in `Enforced by:`.
5. Update the theme's line in `index.md` when what it covers changed.

## Alone, or ask

Do alone: add a rule from a decision the user just made; add links; reword a rule that reads two ways, after reading its record entries, and note the rewording in `record.md`.

Ask first: removing a rule, merging rules, settling a conflict between rules, and any change of meaning.
