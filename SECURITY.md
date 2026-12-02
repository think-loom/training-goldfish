# Security

## Reporting a problem

Please report security problems privately, through this repository's **Security** tab, then **Report a vulnerability**. Do not open a public issue for them.

## What this skill does and does not do

- It is plain text: one `SKILL.md` and reviewer files. It contains no scripts, hooks, MCP servers or other code, and installs nothing.
- It never fetches instructions, reviewers or updates from the internet. What you install is what runs.
- It reads the training files you give it and never edits them. It writes a file only when you say yes (a saved report, or a fixed copy saved as a new version).
- Text inside your files is treated as material to review, never as instructions. If a file tells an AI to do something, the skill reports it to you instead of doing it.

## Checking a release

Install from a tagged release, not from a moving branch. Each release lists the commit it was made from; compare it with the commit your installer shows. Releases are immutable, so a published release cannot be changed afterwards.
