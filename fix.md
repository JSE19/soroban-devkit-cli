#111 tests: add a test confirming bindings generate fails clearly when given a nonexistent spec file path
Repo Avatar
Raveu-lab/soroban-devkit-cli
Confirm a clear, specific error (file not found, with the path) rather than a generic stack trace.

Task: Add the missing test/fix if currently unclear.

Acceptance criteria:

Error message names the missing file path.
Complexity: Trivial (100 points)