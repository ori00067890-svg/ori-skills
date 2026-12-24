---
name: verify
description: Evidence before claims. Use before saying that work is done, fixed or passing, and before a commit or a pull request.
---

# Verify

Before you say it works:

1. Name the command or action that would prove the claim.
2. Run it now, on the final code. A run from before the last edit does not count.
3. Read the whole result: exit code, failures, skipped tests, warnings.
4. Report what you saw: "42 tests passed, 1 skipped (needs network)".

| Claim | Proof |
|---|---|
| Tests pass | The full test command, with no failures |
| Bug is fixed | The original failing case now works |
| Feature works | You used it the way a user would, and saw the result |
| Requirements are met | You checked each one, not only the tests |
| Another agent finished | You looked at its diff and results, not only its report |

If something failed or could not be checked, say exactly that. "Should work" means you have not checked.
