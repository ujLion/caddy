# Repository Instructions

## Atomic commits

- Keep every commit atomic: each commit must contain one cohesive, independently understandable change.
- Do not mix unrelated fixes, refactors, formatting, generated files, or dependency updates in the same commit.
- Split a task into multiple commits when its parts can be reviewed, reverted, or shipped independently.
- Keep tests and documentation in the same commit as the behavior they directly support.
- Preserve unrelated user changes; never include them in the task's commit.
- Before proposing or creating a commit, inspect the diff and verify that its scope matches the commit message.

## Commit message after every task

- After every completed task, output a ready-to-use commit message, even when no commit was created.
- Use Conventional Commits format: `type(scope): concise imperative summary`.
- Choose the narrowest accurate type and scope. Common types include `feat`, `fix`, `refactor`, `test`, `docs`, `build`, `ci`, and `chore`.
- If the completed task requires multiple atomic commits, output one commit message for each commit in the intended order.
- Do not claim that a commit was created unless it was actually created.
