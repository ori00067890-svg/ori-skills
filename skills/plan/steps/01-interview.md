# Step 1: Interview

Goal: understand what Ori wants, and why, well enough that no builder has to guess.

## Look first

In an existing project, read what the idea touches before you ask anything. Finding facts is your job: never ask what the code, the docs or Ori's message already answers. Look up anything that may have changed, such as library versions or API limits.

## Ask in rounds

Think of the plan as a tree of decisions, where some depend on others.

1. In each round, ask only what can be decided now. A question that depends on another open answer waits for a later round.
2. Ask at most 6 questions a round, most important first. Number them, so Ori can answer "1 yes, 2 no".
3. Give each question your recommendation and a short reason. Word it so that "yes" accepts the recommendation.
4. Then stop and wait for the answers.

Open the first round with two or three sentences on what you understood, and why you think Ori wants it, so Ori can correct you. If you cannot tell the purpose, that is your first question, asked openly, without suggested answers.

Example of one question (Ori sees it in Hebrew):

> **2. What happens when the file is too big?** I would stop with a clear message, because a partial analysis can mislead. OK?

**Ori decides** what it does, who uses it, what is in and out, and any choice that affects cost, security, privacy, or is hard to undo.
**You decide** the rest, such as libraries, file layout and naming. Record each as your call, so Ori can object.

If an answer is vague, contradicts an earlier one, or makes the work much bigger, say so plainly and ask again. If you think an idea is wrong, say why and offer something better.

## Cover this ground

Use it to notice gaps. Do not read it out, and skip what does not apply.

- Purpose: what problem, for whom, how Ori will know it worked
- Behaviour: the main path from start to finish, inputs, outputs
- When things go wrong: bad input, no network, partial results, running it twice
- Scope: what is deliberately left out
- Environment: where it runs, what it connects to, existing code it must fit
- Security: secrets, untrusted input, permissions, sensitive data in output or logs. If it scans or touches other systems: which ones, who allowed it, and what stops it from going beyond them
- Proof: the few behaviours that must be tested

## Size

- A small change: recommend `/ori:quick`. If Ori prefers to stay here, ask one short round and write a short spec with a single phase.
- Really several projects: say so, agree on the order, and plan only the first.

## Save as you go

After the first answers, create `.work/<feature>/progress.md` and `.work/<feature>/01-plan/spec.md` using the templates in step 2 (read that file now). Then after each round update the spec's Decisions and Open questions, so a closed session loses nothing.

## Done

When another question would not change what gets built, tell Ori in one line that you are writing the spec, and go to step 2.
