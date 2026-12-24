# General code standards

The project's own conventions win over this file. Skip anything a linter or formatter already enforces.

## Only what was asked
- No features, options, parameters or abstractions that the spec does not need.
- No changes to unrelated code. Mention a problem you notice there, do not fix it.
- Remove what the change makes unused: imports, functions, files, commented-out code.

## Simple
- Pick the plainest solution that meets the requirement. Reuse what the project, the standard library or an existing dependency already offers.
- A new dependency needs a reason, written in the PR.
- One function does one thing. If its name needs "and", split it.
- Return early instead of nesting deeply.

## Readable
- Names say what a thing is or does. No unexplained abbreviations, and no magic numbers.
- Comments explain why, not what. If a comment explains confusing code, simplify the code.
- Follow the style, structure and naming of the files around it.

## No duplication
- The same rule or logic lives in one place. Two lines that only look alike may stay apart.

## No silent guesses
- Never swallow an error or return a made-up value. Fail with a message that says what went wrong and what to do.
- An assumption that affects behaviour is written in the PR.

## Tests
- Important behaviour and every fixed bug has a test. Test through the public interface, so the test survives a rewrite of the internals.
- Expected values come from the spec or a worked example, not from the code under test.
- Tests do not depend on order, real time, the network or leftovers from other tests.
