#102 tests: add a test confirming sdev config init twice without --force fails with a specific message
Repo Avatar
Raveu-lab/soroban-devkit-cli
Confirm the exact wording of the overwrite-protection error is specific and actionable (mentions --force), not generic.

Task: Add/verify the test and message.

Acceptance criteria:

Error message explicitly mentions the --force flag as the way to proceed.
Complexity: Trivial (100 points)