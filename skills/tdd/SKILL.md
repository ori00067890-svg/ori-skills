---
name: tdd
description: Test-first loop. Use when writing or changing code behaviour that can be tested, before writing the code.
---

# TDD

One behaviour at a time:

1. **Red.** Write one test for the next behaviour, through the public interface. Run it. It must fail because the behaviour is missing, not because of a typo or an import. If it passes, it proves nothing: fix the test.
2. **Green.** Write the least code that passes. Run the test, then the related tests.
3. **Tidy.** Improve names and remove duplication you just created, with the tests still passing.
4. Commit, and take the next behaviour.

Do not write all the tests first. What you learn from one shapes the next.

## A test worth keeping

- Its name states the behaviour: `test_empty_file_exits_with_code_2`.
- Its expected value comes from the spec or a worked example. A test that computes the answer the way the code does can never fail.
- It breaks when behaviour changes, not when the internals are rewritten.
- It replaces only what is outside your control, such as network and time, and the replacement acts like the real thing.

## When there is no test

Settings, documentation, throwaway experiments and pure layout need none. Say how you checked them instead. If the code is hard to test, that is usually a design problem: simplify the interface before reaching for mocks.
