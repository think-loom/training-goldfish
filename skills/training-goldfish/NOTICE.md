# NOTICE

Training Goldfish is built on the Elephant Goldfish Model (EGM), https://github.com/google/elephant-goldfish-model, Copyright 2026 Google LLC, licensed under the Apache License, Version 2.0 (see `LICENSE`). EGM's README states: "This is not an officially supported Google product." Training Goldfish is an independent project and not a Google product either.

Changes made by Think Loom (2026-12-02):

- `SKILL.md`: new. Follows EGM's method (an elephant that holds the context, goldfish reviewers that start without the earlier conversation, findings checked and merged, agreement used as a signal) for training material instead of software design documents.
- `reviewers/first-time-learner.md`: adapted from EGM `agents/comprehension.md`.
- `reviewers/builder.md`: adapted from EGM `agents/implementation_readiness.md`.
- `reviewers/template-checker.md`: adapted from EGM `agents/structural.md`.
- `reviewers/source-checker.md`: adapted from EGM `agents/codebase_details.md`.
- `reviewers/quiz-checker.md`, `reviewers/trainer.md`, `reviewers/your-own-reviewer.md`: new, written in the format of EGM's reviewers.

Each adapted file starts with a comment that says what it was adapted from and what changed.
