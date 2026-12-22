#110 docs: add a short section on how config file discovery interacts with monorepo setups
Repo Avatar
Raveu-lab/soroban-devkit-cli
If a user runs sdev from a subdirectory of a larger project, confirm and document whether it searches upward for sdev.config.json or only checks cwd.

Task: Add an accurate note based on real current lookup behavior.

Acceptance criteria:

Note matches real lookup behavior exactly.
Complexity: Trivial (100 points)