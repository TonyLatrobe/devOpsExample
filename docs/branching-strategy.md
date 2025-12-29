# Branching Strategy

- `dev`: integration branch for new features
- `testing`: used for manual / automated QA
- `rc`: release candidate branch
- `main`: production history (rebased from `rc`)

Feature branches are merged into `dev`, which is then merged into `testing` and `rc`.
